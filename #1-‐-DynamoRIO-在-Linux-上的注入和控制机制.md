## DynamoRIO 在 Linux 上的注入和控制机制

### 一、注入机制:LD_PRELOAD

DynamoRIO 在 Linux 上主要使用 **LD_PRELOAD** 机制进行注入。以下是完整的步骤演示:

#### 1. **启动脚本 (`drrun`)**
用户通过 `drrun` 脚本启动目标程序:
```bash
# tools/dynamorio (即 drrun)
#!/bin/sh
# 设置 DynamoRIO 库路径
dr_lib_path=$DYNAMORIO_HOME/lib32/release
# 设置 LD_PRELOAD 环境变量
LD_PRELOAD=$dr_lib_path/libdrpreload.so ./your_app
```

#### 2. **预加载库 (preload.c) - 注入入口点**
preload.c 中的 `_init()` 函数是 DynamoRIO 获取控制权的第一步:

```c
// 当动态链接器加载 libdrpreload.so 时,_init() 会在 main() 之前执行
int _init()
{
    // 步骤1: 初始化 DynamoRIO 运行时环境
    if (dynamorio_app_init() == 0) {  // 成功返回0
        // 步骤2: 接管应用程序的控制权
        dynamorio_app_take_over();
    }
    return 0;
}
```

**关键时序:**
```
ELF加载器 → 加载libdrpreload.so → 调用_init() → 调用main()之前
          ↓
      DynamoRIO获得控制权
```

#### 3. **初始化过程 (`dynamorio_app_init`)**
dynamo.c 中的初始化流程:

```c
int dynamorio_app_init(void)
{
    // 初始化系统调用
    init_syscalls();
    
    // 解析选项
    options_init();
    
    // 设置工具状态(TLS)
    os_tls_init();
    
    // 创建第一个线程上下文
    dcontext = create_new_dynamo_context(true/*initial*/);
    
    // 初始化各个模块
    heap_thread_init(dcontext);
    os_thread_init(dcontext);
    fcache_thread_init(dcontext);  // 代码缓存
    fragment_thread_init(dcontext); // 片段管理
    
    LOG("DynamoRIO initialized, taking over...\n");
    return 0;  // 成功
}
```

#### 4. **接管控制 (`dynamorio_app_take_over`)**
dynamo.c 中的接管过程:

```c
void dynamorio_app_take_over_helper(dr_mcontext_t *mc)
{
    dcontext_t *dcontext = get_thread_private_dcontext();
    
    LOG("Taking over at PC=" PFX "\n", mc->xip);
    
    // 保存应用程序当前的寄存器状态
    // mc->xip 指向应用程序的入口点(通常是 _start)
    
    // 切换到 DynamoRIO 的控制流
    // 进入 dispatch 循环
    dispatch(dcontext);
    
    // 永不返回 - 所有后续执行都在 DynamoRIO 控制下
    ASSERT_NOT_REACHED();
}

// 汇编入口点(在 x86.asm 或类似文件中)
void dynamorio_app_take_over(void)
{
    // 保存所有寄存器
    // 构造 mcontext 结构
    // 调用 dynamorio_app_take_over_helper()
}
```

### 二、执行控制流程

一旦 DynamoRIO 接管控制,所有应用程序代码都通过 dispatch 循环执行:

```
应用程序执行流程:
┌─────────────────────────────────────────┐
│  1. ELF加载器启动                         │
│     - 加载libdrpreload.so                │
│     - 调用 _init()                       │
└─────────────────┬───────────────────────┘
                  ↓
┌─────────────────────────────────────────┐
│  2. DynamoRIO初始化                      │
│     - dynamorio_app_init()              │
│     - 设置TLS、堆、代码缓存               │
└─────────────────┬───────────────────────┘
                  ↓
┌─────────────────────────────────────────┐
│  3. 接管控制                              │
│     - dynamorio_app_take_over()         │
│     - 保存应用程序上下文                  │
│     - 进入 dispatch() 循环               │
└─────────────────┬───────────────────────┘
                  ↓
         ┌────────────────┐
         │  dispatch()    │ ←──────────┐
         │  循环          │            │
         └────────┬───────┘            │
                  ↓                     │
         ┌────────────────┐            │
         │ 查找fragment   │            │
         │ fragment_lookup│            │
         └────────┬───────┘            │
                  ↓                     │
         是否已缓存?                     │
                  ├─→ 是 ───────────┐  │
                  │                 │  │
                  ↓ 否              ↓  │
         ┌────────────────┐  ┌─────────────┐
         │ 构建基本块      │  │ 进入代码缓存 │
         │build_basic_block│  │enter_fcache  │
         └────────┬───────┘  └─────┬───────┘
                  │                 │
                  ├─────────────────┤
                  ↓                 │
         ┌────────────────┐        │
         │ 解码指令        │        │
         │ decode_instr   │        │
         └────────┬───────┘        │
                  ↓                 │
         ┌────────────────┐        │
         │ 生成到缓存      │        │
         │ emit_fragment  │        │
         └────────┬───────┘        │
                  │                 │
                  └─────────────────┘
                           │
                           └───────────┘
                           循环继续
```

### 三、实际示例

#### 创建测试程序:
```bash
# 创建简单的C程序
cat > hello.c << 'EOF'
#include <stdio.h>
int main() {
    printf("Hello from app!\n");
    return 0;
}
EOF

gcc -o hello hello.c
```

#### 使用 DynamoRIO 运行:
```bash
# 方法1: 使用 drrun 脚本
./tools/dynamorio -v ./hello

# 方法2: 直接使用 LD_PRELOAD
LD_PRELOAD=lib32/release/libdrpreload.so ./hello

# 方法3: 使用客户端
./tools/dynamorio -client samples/libinscount.so 0 "" -- ./hello
```

#### 内部执行流程:
```
1. ELF加载器加载 hello 可执行文件
2. ELF加载器发现 LD_PRELOAD=libdrpreload.so
3. 加载 libdrpreload.so,调用其 _init()
4. _init() 调用 dynamorio_app_init()
   - 初始化所有 DynamoRIO 子系统
5. _init() 调用 dynamorio_app_take_over()
   - 保存应用程序入口点地址
   - 进入 dispatch() 循环
6. dispatch() 开始处理应用程序代码:
   - 查找 main 函数的基本块
   - 未找到,调用 build_basic_block()
   - 解码 main 函数的指令
   - 生成到代码缓存
   - 执行缓存中的代码
7. 遇到 printf 调用:
   - linkstub 返回 dispatch
   - dispatch 查找 printf 的 fragment
   - 构建并执行
8. 程序退出:
   - 应用程序调用 exit()
   - DynamoRIO 拦截(pre_system_call)
   - 清理资源
   - 执行真实的 exit 系统调用
```

### 四、子进程传播

os.c 中处理子进程的 LD_PRELOAD 传播:

```c
// 当应用程序 fork/clone 创建子进程时
if (TEST(CLONE_VM, flags)) {  // 新线程
    // 线程共享地址空间,DynamoRIO 已在内存中
    // 只需初始化新线程的 TLS
} else {  // 新进程
    // 确保 LD_PRELOAD 被传递给子进程
    set_environment_variable("LD_PRELOAD", "libdrpreload.so");
    // 子进程启动时会重复注入流程
}
```

这就是 DynamoRIO 在 Linux 平台上完整的注入和控制机制!核心思想是利用 LD_PRELOAD 在程序启动早期获得控制权,然后通过 dispatch 循环接管所有后续执行。
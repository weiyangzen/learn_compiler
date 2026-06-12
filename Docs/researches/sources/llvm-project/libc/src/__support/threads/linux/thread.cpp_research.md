# Research: sources/llvm-project/libc/src/__support/threads/linux/thread.cpp

## Purpose
Implements Linux thread creation, join, detach, waiting, naming, and exit for libc's internal `Thread` abstraction using `clone`, TLS setup, stack allocation, and clear-tid futex waiting.

## Important APIs/Data Structures
Key helpers are `alloc_stack`, `free_stack`, `cleanup_thread_resources`, `StartArgs`, `get_start_args_addr`, and `start_thread`. Implemented methods include `Thread::run`, `join`, `detach`, `wait`, equality, `set_name`, `get_name`, and `thread_exit`.

## Control Flow
`run()` allocates or validates a stack, initializes TLS, lays `StartArgs`, `ThreadAttributes`, and a clear-tid futex onto the child stack, then calls `clone` with VM/thread/TLS/clear-tid flags. The child discovers start args from frame-pointer-dependent stack layout and calls the POSIX or C runner. `join()` establishes an exclusive joiner, waits for clear-tid zero, copies return value, and frees resources. `detach()` either marks joinable threads detached or waits for an exiting thread and cleans it up. `thread_exit()` runs thread-local destructors, transitions detach state, frees detached resources, and exits through `SYS_exit`.

## Dependencies
Depends on app/TLS configuration, atomics, syscall wrappers, mmap/mprotect/munmap, errno/fcntl/mman macros, Linux clone/prctl/sched/syscall headers, futex utilities, and architecture-specific frame-pointer/register behavior.

## Integration Points
Backs POSIX pthread and C11 thread APIs on Linux. It integrates with `thread.cpp` for TSS and atexit callbacks, `identifier.h` through `self.attrib->tid`, and Linux `/proc/self/task/<tid>/comm` for thread names.

## Risks
This file is highly architecture-sensitive. Risks include incorrect stack alignment, frame-pointer omission, TLS cleanup order, freeing the current stack, clone argument order, joiner race detection, detached clear-tid lifetime, and small default stack size.

## Test/Build Signals
Build must preserve `-fno-omit-frame-pointer`. Runtime tests should cover POSIX and C runners, user and owned stacks, guard pages, join return values, self and mutual join rejection, detach-before-exit and detach-after-exit, thread names, TLS destructors, and architecture variants.

# Research: sources/linux/include/linux/sched/task_stack.h

## Purpose
Defines helpers for accessing, pinning, validating, and accounting kernel stacks associated with tasks.

## Important APIs/Data Structures
Provides `task_stack_page()`, `setup_thread_stack()`, `end_of_stack()`, `try_get_task_stack()`, `put_task_stack()`, `exit_task_stack_account()`, `task_stack_end_corrupted()`, `object_is_on_stack()`, `thread_stack_cache_init()`, `stack_not_used()`, `set_task_stack_end_magic()`, and `kstack_end()`.

## Control Flow
With `CONFIG_THREAD_INFO_IN_TASK`, task stack access reads `task->stack` directly and non-current stack access can be refcounted. Without it, thread_info is copied onto the new stack during setup. Stack end calculation depends on stack growth direction. Sentinel magic detects overflow/corruption.

## Dependencies
Includes scheduler, magic, refcount, and KASAN headers; depends on THREAD_SIZE, stack growth direction, thread_info layout, KASAN tag reset, and debug stack usage config.

## Integration Points
Used by fork setup, stack unwinding/debugging, proc/task diagnostics, overflow checks, and stack cache initialization.

## Risks
Accessing another task stack without `try_get_task_stack()` can race with exit when stack refcounting is enabled. End-of-stack calculations are architecture-layout sensitive. KASAN tags must be reset before stack range checks.

## Test/Build Signals
Build with THREAD_INFO_IN_TASK, VMAP stacks, KASAN, and DEBUG_STACK_USAGE combinations. Runtime signals include stack overflow sentinel checks, stack usage reporting, and task exit stack lifetime tests.

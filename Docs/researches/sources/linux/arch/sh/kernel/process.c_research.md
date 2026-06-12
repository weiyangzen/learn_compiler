# Research: sources/linux/arch/sh/kernel/process.c

## Purpose
Common SH task-structure duplication and thread-state lifetime helpers, including stack protector guard export.

## Important APIs/Data Structures
- Key functions: `arch_dup_task_struct()`, `free_thread_xstate()`, `arch_release_task_struct()`, `arch_task_cache_init()`, `init_thread_xstate()`
- Exported symbols: `__stack_chk_guard`

## Control Flow
arch_dup_task_struct() copies task state, free/init helpers manage thread xstate allocations, and arch_task_cache_init()/arch_release_task_struct() cover task-structure lifecycle details specific to SH.

## Dependencies
- Included headers indicate dependencies on `linux/mm.h`, `linux/kernel.h`, `linux/slab.h`, `linux/sched/signal.h`, `linux/sched/task_stack.h`, `linux/export.h`, `linux/stackprotector.h`, `asm/fpu.h`, `asm/ptrace.h`.

## Integration Points
Used by generic fork/exit paths and by FPU-aware process code in process_32.c. The exported __stack_chk_guard ties architecture startup into compiler-emitted stack protector checks.

## Risks
Thread-state duplication must preserve exactly the state that later switch and signal code expects. FPU/xstate lifetime bugs commonly surface as crashes only after fork/exec or exit paths.

## Test/Build Signals
- Build signals are successful export of __stack_chk_guard and linkage of the thread-xstate helpers. Runtime signals are stable fork/exit behavior and correct lazy-FPU state ownership.
- The file also exposes exported symbols that should appear in the built kernel/module symbol table.

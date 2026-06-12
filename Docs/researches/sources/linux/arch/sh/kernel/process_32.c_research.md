# Research: sources/linux/arch/sh/kernel/process_32.c

## Purpose
32-bit SH process execution and context-switch helpers.

## Important APIs/Data Structures
- Key functions: `show_regs()`, `start_thread()`, `flush_thread()`, `copy_thread()`, `__switch_to()`, `__get_wchan()`
- Syscall-facing entry points: `ret_from_fork()`, `ret_from_kernel_thread()`
- Exported symbols: `start_thread`

## Control Flow
show_regs() formats register dumps, start_thread() initializes user register state for exec, flush_thread() clears thread-local machine state, copy_thread() builds the child kernel stack and pt_regs image for fork/kernel threads, __switch_to() performs the architecture-specific task switch, and __get_wchan() unwinds a blocked task to find its sleep site.

## Dependencies
- Included headers indicate dependencies on `linux/module.h`, `linux/mm.h`, `linux/sched/debug.h`, `linux/sched/task.h`, `linux/sched/task_stack.h`, `linux/slab.h`, `linux/elfcore.h`, `linux/fs.h`, `linux/ftrace.h`, `linux/hw_breakpoint.h`.

## Integration Points
Works with signal delivery, ptrace hardware breakpoints, ftrace-aware register dumps, and the assembly return paths ret_from_fork/ret_from_kernel_thread defined elsewhere.

## Risks
This file defines the live ABI between scheduler, exec, fork, and return-to-user assembly. Small layout errors can break every process creation or context switch.

## Test/Build Signals
- Build signals include the exported start_thread symbol and successful linkage to the return stubs. Runtime signals are working fork/exec, correct register dumps, and sane wait-channel reporting.
- The file also exposes exported symbols that should appear in the built kernel/module symbol table.

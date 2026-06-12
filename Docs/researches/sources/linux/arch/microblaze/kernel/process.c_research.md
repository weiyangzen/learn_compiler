# Research: sources/linux/arch/microblaze/kernel/process.c

## Purpose
Handles MicroBlaze task register dumps, thread creation state, and a few architecture task-management hooks.

## Important APIs/Data Structures
Implements `show_regs()`, `flush_thread()`, `copy_thread()`, `__get_wchan()`, `start_thread()`, `elf_core_copy_task_fpregs()`, and `arch_cpu_idle()`. It uses `struct pt_regs`, `struct cpu_context`, and `struct kernel_clone_args`.

## Control Flow
`show_regs()` prints the full saved register set. `copy_thread()` has separate paths for kernel threads and user threads: kernel threads zero saved state and arrange to enter `ret_from_kernel_thread`, while user clones copy the current `pt_regs`, possibly replace user SP/TLS, normalize MSR bits for the return path, and point the saved context at `ret_from_fork`. `start_thread()` prepares execve entry state by setting PC, SP, and user-mode MSR bits. The remaining hooks are mostly stubs.

## Dependencies
Depends on entry-path return trampolines from `entry.S`, scheduler task-stack helpers, and cacheflush headers.

## Integration Points
Used by generic fork/clone/exec, crash reporting, and core dump logic.

## Risks
The MSR bit massaging in `copy_thread()` is architecture-critical; a wrong combination would break return-to-user or interrupt behavior in child tasks. Several helper hooks are placeholders or minimal implementations.

## Test/Build Signals
Runtime signals are successful fork/kernel-thread start and sensible register dumps. `pm_power_off` is exported for broader kernel use.

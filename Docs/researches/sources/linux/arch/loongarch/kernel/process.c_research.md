# Research: sources/linux/arch/loongarch/kernel/process.c

## Purpose
Handles LoongArch task/thread architecture state management: starting new userspace threads, duplicating task state, setting up kernel/user child contexts, stack classification, and CPU backtrace IPIs.

## Important APIs/data structures
- `start_thread()`, `arch_dup_task_struct()`, `copy_thread()`, and `__switch_to` companion state fields are the key task-lifecycle hooks.
- `struct thread_struct` fields like `reg01`, `reg03`, `sched_ra`, `csr_*`, and saved FP/LBT state drive context startup.
- Stack helpers include `get_stack_info()`, `in_task_stack()`, `in_irq_stack()`, and `stack_top()`.
- Backtrace helpers use per-CPU `call_single_data_t backtrace_csd`.

## Control flow
- `start_thread()` strips privilege bits, clears FP/LBT enablement, resets live-context flags, seeds userspace PC/SP, and reinitializes FP control state.
- `arch_dup_task_struct()` first saves any live hardware FP/SIMD state from the current task, then copies task state carefully depending on whether the task has used math or LBT.
- `copy_thread()` builds either a kernel-thread context that returns through `ret_from_kernel_thread_asm` or a userspace child context cloned from current regs and returning through `ret_from_fork_asm`.
- Stack helpers classify a given stack pointer against task and IRQ stack ranges to support unwinding and diagnostics.
- Backtrace triggering sends asynchronous IPIs using per-CPU call-single data while guarding against reuse when a target CPU appears hung.

## Dependencies
- Scheduler/task core, ptrace hardware breakpoint helpers, unwind support, FP/LBT save/restore helpers, and CPU/IRQ stack layout.
- Assembly return paths declared as `ret_from_fork_asm`, `ret_from_kernel_thread_asm`, and `restore_and_ret`.

## Integration points
- Cooperates with `switch.S` for low-level context switching and with `signal.c`/`ptrace.c` via shared `pt_regs` and FP state.
- Backtrace IPI support feeds generic NMI backtrace infrastructure.

## Risks
- Lazy FP/SIMD/LBT ownership means duplication must save hardware state before copying or children inherit stale register images.
- Kernel-thread and user-thread setup paths are highly ABI-sensitive; wrong saved registers break process startup.
- Stack classification assumes current task context for IRQ stack checks.

## Test/build signals
- Core build-time architecture hook coverage is strong because fork/clone, exec, and stack tracing depend on it.
- Runtime signals include successful fork/clone/exec, correct TLS setup, working `wchan`, and reliable CPU backtraces.

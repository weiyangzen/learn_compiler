# Research: sources/linux/arch/openrisc/kernel/process.c

## Purpose
Core OpenRISC task lifecycle code: idle/restart hooks, thread setup, fork register initialization, ELF register dumping, and simple blocked-stack unwinding.

## Important APIs/Data Structures
- functions: `machine_restart`, `default_power_off`, `machine_halt`, `machine_power_off`, `arch_cpu_idle`, `flush_thread`, `copy_thread`, `start_thread`
- declarations: `EXPORT_SYMBOL`, `ret_from_fork`
- data structures/types: `struct thread_info`, `struct pt_regs`, `struct can`, `struct needs`, `struct task_struct`, `struct kernel_clone_args`, `struct user_regs_struct`
- macros/constants: `__KERNEL_SYSCALLS__`

## Control Flow
The file splits between machine lifecycle hooks and per-task setup: fork/exec paths populate new register state, `start_thread` installs a new user context, and task diagnostics walk saved frames when needed.

## Dependencies
- Direct includes: `linux/cpu.h`, `linux/errno.h`, `linux/sched.h`, `linux/sched/debug.h`, `linux/sched/task.h`, `linux/sched/task_stack.h`, `linux/kernel.h`, `linux/export.h`

## Integration Points
- Consumed by neighboring architecture code through entry points such as `machine_restart`, `default_power_off`, `machine_halt`, `machine_power_off`, `arch_cpu_idle`.
- Hooks into generic kernel subsystems such as scheduling, tracing, MM, clockevents, device tree, or module loading depending on the specific entry points in this file.

## Risks
The main risks are architecture-specific drift and weak test coverage: low-level code here often compiles cleanly even when register assumptions, memory ordering, or ABI details are wrong.

## Test/Build Signals
Useful signals are clean compilation with the surrounding architecture config enabled and runtime exercise of the subsystem paths this file implements.

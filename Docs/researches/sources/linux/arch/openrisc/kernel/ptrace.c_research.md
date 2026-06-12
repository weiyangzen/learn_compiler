# Research: sources/linux/arch/openrisc/kernel/ptrace.c

## Purpose
OpenRISC ptrace and syscall-trace implementation. It exposes register sets, stack register helpers, and the arch hooks used by audit, seccomp, and debuggers.

## Important APIs/Data Structures
- functions: `genregs_get`, `genregs_set`, `fpregs_get`, `fpregs_set`, `regs_query_register_offset`, `regs_within_kernel_stack`, `regs_get_kernel_stack_nth`, `ptrace_disable`
- data structures/types: `struct pt_regs`, `struct user_regs_struct`, `struct task_struct`, `struct user_regset`, `struct membuf`, `enum or1k_regset`, `struct __or1k_fpu_state`, `struct user_regset_view`
- macros/constants: `REG_OFFSET_NAME`, `REG_OFFSET_END`

## Control Flow
Ptrace requests are translated into register-set reads or writes, while syscall-enter and syscall-leave hooks cooperate with tracing/audit code to adjust or observe the live register frame.

## Dependencies
- Direct includes: `linux/kernel.h`, `linux/sched.h`, `linux/sched/task_stack.h`, `linux/string.h`, `linux/mm.h`, `linux/errno.h`, `linux/ptrace.h`, `linux/audit.h`

## Integration Points
- Consumed by neighboring architecture code through entry points such as `genregs_get`, `genregs_set`, `fpregs_get`, `fpregs_set`, `regs_query_register_offset`.
- Hooks into generic kernel subsystems such as scheduling, tracing, MM, clockevents, device tree, or module loading depending on the specific entry points in this file.

## Risks
Ptrace code is ABI-sensitive because userspace debuggers, core-dump tooling, and seccomp/audit all expect exact register numbering and side effects.

## Test/Build Signals
Useful signals are clean compilation with the surrounding architecture config enabled and runtime exercise of the subsystem paths this file implements.

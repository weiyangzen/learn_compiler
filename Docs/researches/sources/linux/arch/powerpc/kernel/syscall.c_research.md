# Research: sources/linux/arch/powerpc/kernel/syscall.c

## Purpose
Implements the PowerPC syscall exception entry path from userspace into the kernel, including KUAP/KUEP handling, tracing hooks, transactional memory abort semantics, compat dispatch, and final syscall invocation.

## Important APIs/data structures
- `notrace long system_call_exception(struct pt_regs *regs, unsigned long r0)`: main syscall entry function.
- Dispatch tables:
  `sys_call_table[]`, `compat_sys_call_table[]`.
- Tracing and entry helpers:
  `do_syscall_trace_enter()`, `user_exit_irqoff()`, `account_cpu_user_entry()`, `account_stolen_time()`.

## Control flow
- Entry begins with KUAP lock and hardirq state assertions, transitions context tracking out of userspace, randomizes the kernel stack, and saves AMR/IAMR state where relevant.
- It records syscall-entry accounting, marks soft IRQ state in pt_regs, and handles a special TM case by forcing `_TIF_RESTOREALL`.
- If the task entered with an active transaction, it dooms the transaction using `tabort` and returns without executing the syscall, except for unsupported `scv` which is converted into `SIGILL`.
- After local IRQ enable, it either runs syscall trace hooks or rejects invalid syscall numbers.
- It then dispatches either through `sys_call_table` directly or `compat_sys_call_table` after truncating registers to 32-bit values for compat tasks.

## Dependencies
- Entry/exit infrastructure: context tracking, irq soft-mask state, KUAP/KUEP, pt_regs accessors.
- TM and SCV helpers from `asm/tm.h` and trap helpers.
- Syscall tables built in `systbl.c`.

## Integration points
- Called from low-level exception entry assembly for system call instructions.
- Hands off to generic tracing, security/audit via `do_syscall_trace_enter()`, and then to the actual syscall implementations in the generated table.

## Risks
- Entry ordering is delicate: AMR/IAMR, KUAP, hard IRQ, context tracking, and TM state all must be synchronized before generic code runs.
- Compat dispatch depends on truncating the right registers and only in the non-wrapper configuration.
- Unsupported `scv` and TM-active cases have special semantics that differ from normal `sc` entry.

## Test/build signals
- Build signals:
  depends on `CONFIG_ARCH_HAS_SYSCALL_WRAPPER`, `CONFIG_COMPAT`, `CONFIG_PPC_TRANSACTIONAL_MEM`, `CONFIG_PPC_PKEY`, and KUAP/KUEP features.
- Useful validation:
  native and compat syscalls, traced syscalls, unsupported `scv` faults, KUAP/KUEP-enabled kernels, and TM-active userspace issuing syscalls.

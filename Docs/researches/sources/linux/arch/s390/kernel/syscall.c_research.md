# Research: sources/linux/arch/s390/kernel/syscall.c

## Purpose
- Supplies s390-specific syscall table generation hooks, non-standard legacy syscalls, and the core `__do_syscall()` entry routine that bridges lowcore trap state into generic syscall enter/exit code.

## Important APIs and Data Structures
- `sys_call_table[__NR_syscalls]`: architecture syscall dispatch table built from generated `asm/syscall_table.h`.
- `SYSCALL_DEFINE5(s390_ipc, ...)`: SysV IPC multiplexer variant with s390 argument ordering.
- `SYSCALL_DEFINE1(s390_personality, ...)`: personality wrapper that preserves the `PER_LINUX32` compatibility bit.
- `void noinstr __do_syscall(struct pt_regs *regs, int per_trap)`: main syscall dispatcher for the s390 entry path.

## Control Flow
- `__do_syscall()` enters from user mode, snapshots lowcore `svc_old_psw` and `svc_int_code`, updates vtime accounting, copies any breaking-event address, and enables interrupts.
- The code reconstructs the syscall number from the SVC immediate or `gpr1`, stores it into `gpr2`, and handles the `restart_syscall` special case that resumes from `restart_block.arch_data`.
- Generic `syscall_enter_from_user_mode_work()` may rewrite the number or request skipping; if not skipped, the dispatcher bounds-checks, applies `array_index_nospec()`, and calls the selected table entry with `pt_regs`.
- `syscall_exit_to_user_mode()` performs the generic slow/fast exit handling after the return value has been placed in `gpr2`.

## Dependencies
- Generated syscall table/header from `arch/s390/kernel/syscalls/Makefile`.
- Generic entry/syscall helpers, ptrace register flags, vtime accounting, and lowcore state populated by s390 entry assembly.
- Optional `CONFIG_SYSVIPC` support for the IPC multiplexer.

## Integration Points
- Signal restart code in `signal.c` depends on the `PIF_SYSCALL`, `orig_gpr2`, `int_code`, and `restart_block.arch_data` conventions established here.
- Entry assembly transfers control into `__do_syscall()` after populating `pt_regs` and lowcore SVC metadata.

## Risks
- s390’s split syscall-number encoding and ptrace ABI are easy to mishandle; wrong `gpr2`/`gpr1` handling would break tracing, seccomp-like rewrites, or syscall skipping.
- The dispatcher runs `noinstr`, so instrumentation or helper misuse can violate entry-path constraints.

## Test/Build Signals
- Build depends on generated `asm/syscall_table.h`; missing or stale generated headers would fail compilation.
- Runtime signals include correct syscall dispatch, working `personality(2)` compatibility behavior, and proper restart/skip semantics under ptrace and signals.

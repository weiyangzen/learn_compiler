# Research: sources/linux/arch/mips/kernel/scall32-o32.S

## Purpose
This file implements the 32-bit o32 syscall entry path for native 32-bit MIPS kernels, including argument marshaling, syscall-table dispatch, restart/error bookkeeping, and ptrace/seccomp tracing hooks.

## Important APIs/data structures
- Entry points: `handle_sys` and `sys_syscall`.
- Embedded syscall table export: `sys_call_table` populated from `syscall_table_o32.h`.
- It stores the active syscall number in `TI_SYSCALL` and writes results/error flags back into the saved `pt_regs` frame.

## Control flow
`handle_sys` saves a minimal register frame, advances EPC to skip the trapping instruction on return, saves `a3` for restart handling, and fetches stack arguments 5-8 from user memory with exception-table coverage. It resolves the effective syscall number, records it in thread info, optionally calls `syscall_trace_enter`, dispatches through `sys_call_table`, normalizes return values into `PT_R2` plus the `a3` error flag convention, and exits through `syscall_exit_partial`. Invalid syscall numbers or bad user stack access route to local error paths. `sys_syscall` is the indirect `syscall()` helper that shifts arguments and tail-calls the selected syscall.

## Dependencies
The file depends on MIPS trap-frame offsets, thread-info flags, generic syscall tracing support from `ptrace.c`, and the generated o32 syscall table header. Optional MIPS MT FPU-affinity hooks can override specific scheduler syscalls.

## Integration points
It is the lowest-level entry point from user mode into the o32 syscall ABI. It integrates with generic tracing, seccomp, audit, and restart logic through the saved `pt_regs` frame and `syscall_trace_enter`.

## Risks
The user-stack argument load sequence is delicate because it mixes open-coded address validation with exception-table fallback. Any mismatch between saved-frame offsets, error-flag conventions, or syscall table layout would break every syscall in the ABI.

## Test/build signals
Build signals are correct assembly and syscall table generation. Runtime signals are functional syscall dispatch, correct restart/error semantics, working ptrace/seccomp syscall stops, and robust handling of indirect `syscall()` plus bad userspace stack pointers.

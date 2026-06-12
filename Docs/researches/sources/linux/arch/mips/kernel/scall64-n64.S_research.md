# Research: sources/linux/arch/mips/kernel/scall64-n64.S

## Purpose
This file implements the native 64-bit syscall entry path for MIPS64 kernels.

## Important APIs/data structures
- Entry point `handle_sys64` or `handle_sys` depending on compat configuration.
- Exported `sys_call_table` built from `syscall_table_n64.h`.
- Saved-frame conventions using `PT_R2`, `PT_R7`, `PT_R26`, and `TI_SYSCALL`.

## Control flow
The handler optionally performs the initial trap-frame save when no compat entry path already did so, advances EPC, saves restart state, records the syscall number in thread info, optionally invokes `syscall_trace_enter`, validates the number against the native 64-bit ABI range, loads the target from `sys_call_table`, executes it, and stores either the normal result or an error-converted result plus error flag into the frame. Unknown syscalls route to `illegal_syscall`, which returns `ENOSYS`.

## Dependencies
It depends on 64-bit trap-frame offsets, the generated native syscall table, and common tracing/exit helpers. The code shares conventions with the n32 and o32 compat entry stubs.

## Integration points
This is the main native user-to-kernel syscall bridge for 64-bit MIPS tasks. It feeds ptrace, seccomp, audit, and tracepoint machinery through the C-level `syscall_trace_enter/leave` helpers.

## Risks
This path is performance-critical and ABI-critical. Table indexing, restart-state preservation, and error-flag handling must exactly match the rest of the MIPS syscall ABI or user-visible breakage is immediate.

## Test/build signals
Build signals are correct assembly and native syscall table emission. Runtime signals are ordinary 64-bit process syscall correctness, `ENOSYS` for unknown calls, and expected tracing/seccomp behavior under instrumentation.

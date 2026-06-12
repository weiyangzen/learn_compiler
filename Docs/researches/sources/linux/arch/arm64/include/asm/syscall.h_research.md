# Research: sources/linux/arch/arm64/include/asm/syscall.h

## Purpose
This header defines the arm64 syscall-tracing and syscall-register access helpers used by generic tracing, seccomp, audit, and ptrace code.

## Important APIs/data structures
Important exports are `syscall_fn_t`, `sys_call_table[]`, optional `compat_sys_call_table[]`, and helpers `syscall_get_nr()`, `syscall_rollback()`, `syscall_get_return_value()`, `syscall_get_error()`, `syscall_set_return_value()`, `syscall_set_nr()`, `syscall_get_arguments()`, `syscall_set_arguments()`, and `syscall_get_arch()`. It also declares `syscall_trace_enter()` and `syscall_trace_exit()`.

## Control flow
The helpers operate directly on `struct pt_regs`. Return-value access sign-extends compat results when the task is 32-bit. `syscall_set_nr()` has the key special case: when setting `nr == -1`, it also forces `-ENOSYS` as the return so skipping a syscall does not accidentally leak the first argument as the return value. Argument getters/setters preserve `orig_x0` semantics explicitly.

## Dependencies
It depends on audit architecture constants, compat detection, `IS_ERR_VALUE`, and the arm64 `pt_regs` layout from `asm/ptrace.h`.

## Integration points
Syscall tracing, seccomp, audit, ptrace emulation, and generic syscall wrappers all depend on this header. The compat architecture reporting matches the seccomp/audit contracts in related headers.

## Risks
These helpers are part of the syscall ABI surface inside the kernel. Mishandling compat sign extension, `orig_x0`, or the skipped-syscall convention would break tracing and syscall interception in subtle ways.

## Test/build signals
Validation comes from syscall tracing, ptrace, seccomp, and compat-user tests. There are no local asserts, but incorrect behavior is often visible in audit records or syscall emulation failures.

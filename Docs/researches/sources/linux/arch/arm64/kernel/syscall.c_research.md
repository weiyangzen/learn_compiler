# Research: sources/linux/arch/arm64/kernel/syscall.c

## Purpose
- Implements EL0 SVC entry handling for native and compat tasks.
- Connects low-level exception entry to syscall tables, tracing hooks, restart semantics, and return-value installation.

## Important APIs/Data Structures
- `do_el0_svc` and `do_el0_svc_compat` are the public exception handlers.
- `el0_svc_common` owns the shared entry/exit logic.
- `invoke_syscall`, `do_ni_syscall`, and `syscall_set_return_value` manage dispatch and results.
- Thread flags such as `_TIF_SYSCALL_WORK`, `_TIF_SINGLESTEP`, and `_TIF_MTE_ASYNC_FAULT` steer side work.

## Control Flow
- Captures `orig_x0` and syscall number into `pt_regs`.
- If an async MTE fault is pending, forces a restart-style return so signal delivery happens before the syscall executes.
- If tracing/seccomp/ptrace work is pending, runs `syscall_trace_enter`, supports the `NO_SYSCALL` skip convention, and later always executes `syscall_trace_exit`.
- Otherwise dispatches to the table entry if in range, or to `do_ni_syscall` if out of range.
- Installs the final return value into registers with `syscall_set_return_value`.

## Dependencies
- Depends on `sys_call_table` and `compat_sys_call_table`, ptrace/syscall tracing hooks, MTE state, random kernel-stack offsetting, and compat arm-private syscall handling.

## Integration Points
- This is the architecture-specific glue between exception entry assembly and generic syscall/ptrace infrastructure.
- Compat fallback integrates with `compat_arm_syscall` for arm-private syscall numbers.

## Risks
- The tracing skip protocol is intentionally subtle because `syscall(-1)` and ptrace skip both use `NO_SYSCALL`.
- Changes here affect every userspace syscall path, so even small mistakes become system-wide regressions.
- MTE async fault precedence is ABI-visible because it changes whether a syscall executes before signal delivery.

## Test/Build Signals
- Separate native and compat entry points make it easy to correlate exception vectors with the correct dispatch table.
- The file is full of thread-flag gates, so runtime testing needs ptrace/seccomp/MTE/singlestep coverage rather than only simple syscalls.

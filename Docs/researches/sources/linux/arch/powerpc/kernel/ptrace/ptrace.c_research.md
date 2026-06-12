# Research: sources/linux/arch/powerpc/kernel/ptrace/ptrace.c

## Purpose
`ptrace.c` is the main PowerPC ptrace and syscall-tracing frontend. It dispatches ptrace requests, coordinates regset-based register access, handles PowerPC-specific hardware-debug ioctls, and implements syscall entry/exit tracing hooks.

## Important APIs/Data Structures
- `ptrace_disable()`: clears stepping state on detach.
- `arch_ptrace()`: primary request dispatcher for native tasks.
- `do_syscall_trace_enter()` / `do_syscall_trace_leave()`: syscall tracing, seccomp, tracepoint, and audit integration.
- `pt_regs_check()`: build-time structural validator for `pt_regs`, `user_pt_regs`, and UAPI offset constants.

## Control Flow
- `arch_ptrace()` handles legacy USER-area reads/writes via `ptrace_get_reg()` / `ptrace_put_reg()` and `ptrace_get_fpr()` / `ptrace_put_fpr()`.
- It handles PowerPC-specific debug requests (`PPC_PTRACE_GETHWDBGINFO`, `...SETHWDEBUG`, `...DELHWDEBUG`) and legacy debug-register requests.
- Bulk register transfers use `copy_regset_to_user()` / `copy_regset_from_user()` with `user_ppc_native_view` and specific regset indices.
- Unknown requests fall back to `ptrace_request()`.
- `do_seccomp()` temporarily repurposes `regs->gpr[3]` as the seccomp ABI return slot, runs `__secure_computing()`, and restores the argument view on success.
- `do_syscall_trace_enter()` runs ptrace syscall-entry reporting, seccomp, syscall-number validation, tracepoints, and audit entry hooks; it can force the syscall to be skipped with return `-1`.
- `do_syscall_trace_leave()` emits audit exit, syscall tracepoint exit, and ptrace syscall-exit notifications.
- `pt_regs_check()` uses `BUILD_BUG_ON` to verify field offsets, register numbering constants, and the assumption that PPC32 and VSX are never enabled together.

## Dependencies
- Depends on the regset and backend helper layer declared in `ptrace-decl.h`.
- Integrates with generic ptrace, audit, seccomp, context tracking, and syscall tracepoint infrastructure.
- Uses PowerPC register-format types and thread flags such as `_TIF_SYSCALL_TRACE`, `_TIF_SYSCALL_EMU`, and `TIF_SINGLESTEP`.

## Integration Points
- This is the ABI-facing frontend for debuggers, tracers, seccomp, and audit on PowerPC.
- `ptrace32.c` delegates many requests back into `arch_ptrace()`.
- `pt_regs_check()` protects the shared contract consumed by `ptrace-view.c`, UAPI headers, and debuggers.

## Risks
- Syscall-entry handling combines multiple policy engines; ordering changes would alter ABI-visible behavior.
- The file preserves several legacy ptrace interfaces alongside regsets, increasing the chance of divergence between old and new access paths.
- Structure layout validation is essential because almost every helper assumes exact `pt_regs` to UAPI correspondence.

## Test/Build Signals
- `BUILD_BUG_ON` coverage in `pt_regs_check()` is a major build-time correctness signal.
- Runtime behavior should be validated by ptrace register access, syscall tracing, seccomp skip paths, and PowerPC-specific breakpoint requests.

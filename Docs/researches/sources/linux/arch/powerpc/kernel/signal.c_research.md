# Research: sources/linux/arch/powerpc/kernel/signal.c

## Purpose
This file contains the common PowerPC signal-delivery logic shared by 32-bit and 64-bit handlers. It manages syscall restart semantics, common FP/VSX/TM state copy helpers, signal-frame placement, and resume-to-user orchestration.

## Important APIs/Data Structures
- State copy helpers such as `copy_fpr_to_user()`, `copy_vsx_to_user()`, and transactional-memory checkpoint variants.
- `get_min_sigframe_size()` and `get_min_sigframe_size_compat()`: ABI helpers for signal-stack sizing.
- `get_sigframe()`: computes the user-space frame location.
- `do_notify_resume()`: final architecture hook on the return-to-user path.
- `signal_fault()`: ratelimited bad-frame reporter.

## Control Flow
- `do_notify_resume()` first handles uprobes and livepatch state, then calls `do_signal()` if signal work is pending, and finally runs generic resume-user-mode work.
- `do_signal()` fetches the pending `ksignal`, handles syscall restart rules through `check_syscall_restart()`, restores saved masks when no signal is delivered, reenables breakpoints, performs rseq signal bookkeeping, and dispatches to `handle_signal32()` / `handle_rt_signal32()` / `handle_rt_signal64()`.
- `get_tm_stackpointer()` detects active transactional-memory state, reclaims the current transaction if necessary, and chooses the checkpointed stack pointer so the signal frame does not corrupt rollback state.

## Dependencies
- Generic Linux signal core, resume-user-mode work, livepatch, uprobes, rseq, and user-copy helpers.
- Hardware breakpoint and transactional-memory architecture support.
- `signal.h` and the architecture-specific signal handler files.

## Integration Points
- Exception return code calls `do_notify_resume()` before entering user mode.
- `signal_32.c` and the 64-bit signal file consume the copy helpers and frame-size logic defined here.
- Transactional-memory and breakpoint subsystems rely on the state transitions this file performs before signal delivery.

## Risks
- Syscall restart semantics differ between classic `sc` and `scv`, so subtle ABI regressions are possible.
- TM handling is preemption-sensitive and must preserve checkpointed state correctly.
- User-frame corruption surfaces only at signal-return time and often turns into SIGSEGV rather than a clean kernel error.

## Test/Build Signals
- Large portions compile conditionally under `CONFIG_VSX`, `CONFIG_PPC_TRANSACTIONAL_MEM`, and `CONFIG_COMPAT`.
- No local tests exist; correctness is exercised through signal delivery, signal return, and syscall restart behavior across supported ABIs.

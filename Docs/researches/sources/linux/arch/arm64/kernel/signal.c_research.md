# Research: sources/linux/arch/arm64/kernel/signal.c

## Purpose
- Implements native AArch64 signal frame construction, restoration, syscall-restart interaction, and signal-delivery ABI for arm64.
- Handles optional architectural contexts beyond GPRs/FPSIMD, including SVE/SME, TPIDR2, ZA, ZT, FPMR, POE, ESR, and GCS.

## Important APIs/Data Structures
- Frame models: `struct rt_sigframe`, `struct rt_sigframe_user_layout`, `struct user_ctxs`, `struct user_access_state`.
- Layout/serialization helpers: `setup_sigframe_layout()`, `setup_sigframe()`, `parse_user_sigframe()`, `restore_sigframe()`.
- Entry/exit paths: `setup_rt_frame()`, `SYSCALL_DEFINE0(rt_sigreturn)`, `handle_signal()`, `arch_do_signal_or_restart()`.
- GCS-specific helpers: `gcs_signal_entry()` and `gcs_restore_signal()`.

## Control Flow
- Delivery begins with `handle_signal()`, which chooses compat vs native framing, snapshots any restartable-sequence state, builds a user frame, and finally updates registers for the handler entry point.
- Native frame setup computes a variable-sized record layout for all active optional contexts, writes each context record, saves altstack and user mask, then updates registers and `pstate` for the handler while normalizing BTI/TCO/SME/GCS-visible state.
- `rt_sigreturn` validates stack alignment, restores GPRs and optional contexts from parsed records, revalidates GCS cap semantics, restores altstack and POE/user-access state, and returns the saved `x0`.
- `arch_do_signal_or_restart()` also mediates syscall restart semantics around debugger-visible PC rewrites and signal disposition.

## Dependencies
- Depends on generic signal code, ptrace register validation, FPSIMD/SVE/SME/GCS/POE/MTE/BTI helpers, VDSO signal trampoline location, and uaccess primitives.
- Shares ABI and validation contracts with `ptrace.c`, `process.c`, and `signal32.c`.

## Integration Points
- Called on every return-to-user path that needs signal delivery or syscall restart handling.
- Defines the userspace-visible arm64 signal frame ABI, including extension-record parsing in `ucontext`.

## Risks
- This file serializes security-sensitive architectural state; accepting malformed context records or restoring inconsistent modes can corrupt execution.
- GCS token handling is intentionally strict to prevent reusable or forged shadow-stack state across signal boundaries.
- Variable-sized context layout makes feature additions ABI-sensitive and easy to regress.

## Test/Build Signals
- Static assertions lock down `siginfo_t` ABI offsets, and `minsigstksz_setup()` derives the advertised minimum altstack size.
- Runtime failures appear as forced segfaults on bad frames or unsupported/invalid context restoration.


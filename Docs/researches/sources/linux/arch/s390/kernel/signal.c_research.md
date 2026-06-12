# Research: sources/linux/arch/s390/kernel/signal.c

## Purpose
- Implements s390-specific signal delivery and return, including classic and realtime signal frames, vector-register extensions, restart semantics, and vDSO-based `sigreturn` trampolines.

## Important APIs and Data Structures
- `struct sigframe` and `struct rt_sigframe`: ABI layouts for old-style and realtime signal handlers, including `_sigregs`, optional `_sigregs_ext`, and return stubs.
- `save_sigregs()/restore_sigregs()` and `save_sigregs_ext()/restore_sigregs_ext()`: marshal PSW, GPRs, access registers, FPU state, and vector registers to and from user stacks.
- `SYSCALL_DEFINE0(sigreturn)` and `SYSCALL_DEFINE0(rt_sigreturn)`: restore blocked masks, altstack state, and register images on handler return.
- `arch_do_signal_or_restart(struct pt_regs *regs)`: main exit-to-user-mode decision point for delivery vs. syscall restart.

## Control Flow
- On delivery, `arch_do_signal_or_restart()` snapshots syscall context from `PIF_SYSCALL`, asks generic signal code for a pending `ksignal`, then either restarts/interupts the syscall or constructs a handler frame.
- `setup_frame()` builds the legacy frame, while `setup_rt_frame()` adds `siginfo`, `ucontext_extended`, altstack state, and realtime return plumbing.
- Both setup paths save user-visible register state, choose a restorer from `SA_RESTORER` or the task’s vDSO, and rewrite `regs` so userspace enters the handler with s390 ABI argument registers.
- Return syscalls copy signal masks and saved contexts back from userspace, validate PSW bits and address-space mode, restore FPU/vector/access-register state, then resume with the saved `gprs[2]` return value.

## Dependencies
- Generic signal infrastructure (`get_signal`, `signal_setup_done`, `restore_saved_sigmask`, restart error codes).
- s390 register/PSW conventions, lowcore syscall metadata, vector facility detection, vDSO symbol lookup, and user access helpers.
- rseq integration via `rseq_signal_deliver()` so restartable sequences are aborted before handlers run.

## Integration Points
- Cooperates with `syscall.c` through `PIF_SYSCALL`, `orig_gpr2`, `int_code`, and restart-block conventions.
- Uses vDSO entry points `sigreturn`, `rt_sigreturn`, and `restart_syscall` when no user-provided restorer is present.
- Preserves ptrace/single-step behavior through `TIF_SINGLE_STEP` and `TIF_PER_TRAP`.

## Risks
- The signal-frame layout is ABI-stable; any mistake in offsets, optional extension sizing, or PSW sanitization would break userspace handlers or open state-leak bugs.
- Return paths trust userspace memory after validation; incomplete checks could permit invalid addressing mode, bad altstack restoration, or corrupted vector state.
- Syscall restart handling is architecture-specific because s390 encodes syscall number and return value in overlapping registers.

## Test/Build Signals
- Built into the s390 kernel signal path and exercised by signal delivery, `sigreturn`, ptrace/single-step tests, vector-register signal-save tests, and syscall-restart tests.
- Observable behavior includes proper `SA_SIGINFO` argument delivery, functioning alternate stacks, and correct restart vs. `-EINTR` outcomes for restartable syscalls.
- vDSO symbol resolution must match the wrappers exported by the s390 vDSO build.

# Research: sources/linux/arch/loongarch/kernel/signal.c

## Purpose
Implements LoongArch signal frame creation and restoration, including extensible FP/LSX/LASX/LBT context records, syscall restart semantics, altstack handling, and `rt_sigreturn`.

## Important APIs/data structures
- `struct extctx_layout` and `_ctx_layout` describe the variable-sized extension records appended to `sigcontext`.
- `setup_sigcontext()`, `restore_sigcontext()`, `setup_rt_frame()`, `handle_signal()`, and `arch_do_signal_or_restart()` are the main control points.
- Protected save/restore helpers exist for FPU, LSX, LASX, and LBT contexts, often calling assembly routines such as `_save_lsx_context()`.
- `rt_sigreturn` is implemented as `SYSCALL_DEFINE0(rt_sigreturn)`.

## Control flow
- Delivery begins in `arch_do_signal_or_restart()`: if a signal is pending, `handle_signal()` adjusts restartable syscall state, invokes `rseq_signal_deliver()`, and builds an `rt_sigframe` on the chosen signal stack.
- `setup_extcontext()` computes which optional contexts are live and allocates aligned extension blocks plus an end marker.
- `setup_sigcontext()` writes general registers and then stores any active FP/SIMD/LBT state, preferring live hardware-save helpers when the current task owns the context.
- `rt_sigreturn` validates the frame, restores the blocked mask, reconstructs general and extension state, handles pending FCSR exception bits, restores altstack state, and returns the user-visible syscall result from `regs->regs[4]`.
- If no signal is delivered, the restart path either rewinds `csr_era` and restores arguments for restartable syscalls or reinstalls the saved signal mask.

## Dependencies
- Generic signal core, rseq, altstack helpers, user access routines, and LoongArch FP/LBT assembly save/restore helpers.
- Register and restart conventions shared with `syscall.c` and lazy exception handlers in `traps.c`.

## Integration points
- Forms part of the userspace ABI for signal handling and must remain compatible with libc/vDSO expectations, including `sigreturn` trampoline offsets in the VDSO.
- Shares context structures with ptrace-like state handling and trap-time lazy context ownership.

## Risks
- This is ABI-critical and highly stateful: wrong alignment, missing magic values, or incorrect live-context decisions break userspace signal return.
- FP/SIMD/LBT contexts may be live in hardware or only in task memory; the protected helpers must handle both cases without races.
- Restart semantics depend on `regs->regs[0]`, `orig_a0`, and `csr_era` matching syscall entry conventions exactly.

## Test/build signals
- Runtime signals include successful signal delivery/return for plain integer, FP, LSX/LASX, and LBT-using tasks, plus correct altstack behavior.
- Failing sigreturn paths intentionally degrade into `SIGSEGV`, which is a useful diagnostic signal.

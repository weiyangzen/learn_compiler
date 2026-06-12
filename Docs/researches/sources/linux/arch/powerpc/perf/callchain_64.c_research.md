# Research: sources/linux/arch/powerpc/perf/callchain_64.c

## Purpose
Implements user-space perf callchain unwinding for 64-bit PowerPC tasks, including recognition of the unified 64-bit signal frame used for both RT and non-RT signals.

## Important APIs/data structures
- `read_user_stack_64()`: 64-bit wrapper around `__read_user_stack()`.
- `struct signal_frame_64`: local description of the 64-bit signal frame layout, including `ucontext`, trampoline words, and siginfo storage.
- Helpers `is_sigreturn_64_address()` and `sane_signal_64_frame()` validate candidate signal frames.
- `perf_callchain_user_64()`: the 64-bit unwinder.

## Control flow
- Starts from sampled NIP/LR/SP in `pt_regs`.
- Reads the next stack pointer from the current frame and, after the first frame, the saved next IP from the frame.
- Detects signal frames when the stack span is large enough, the next IP or early LR matches the sigreturn trampoline, and embedded `pinfo`/`puc` pointers are self-consistent.
- For signal frames it reloads NIP/LR/SP from the saved user register set, resets unwind level, emits a `PERF_CONTEXT_USER` marker, and continues.
- Otherwise it stores LR for the first frame or the frame-saved IP later, then advances to the next stack frame until limits are reached.

## Dependencies
- Depends on 64-bit PowerPC signal/ucontext ABI, VDSO symbol `sigtramp_rt64`, and register indices like `PT_NIP`, `PT_LNK`, and `PT_R1`.
- Uses stack safety helpers from `callchain.h`.

## Integration points
- Invoked from `perf_callchain_user()` when the current task is not 32-bit.
- Must remain synchronized with 64-bit signal-frame construction and VDSO trampolines for correct unwinding across signal handlers.

## Risks
- Signal-frame recognition combines address heuristics and pointer sanity checks; changes in ABI or VDSO placement can cause truncated or incorrect user callchains.
- Sampling-context reads require fault-free behavior; misvalidation can either lose callchain depth or risk bad memory accesses.

## Test/build signals
- Always part of PPC64 perf callchain support through the Makefile’s `callchain_$(BITS).o`.
- Unified RT/non-RT handling reduces code duplication but makes the single local frame description high-impact if it goes stale.

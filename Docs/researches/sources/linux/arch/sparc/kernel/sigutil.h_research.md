# Research: sources/linux/arch/sparc/kernel/sigutil.h

## Purpose
This header defines the shared helper interface for SPARC signal code that needs to save or restore FPU state and buffered register-window state as part of signal frame handling.

## Important APIs/Data Structures
- `save_fpu_state(struct pt_regs *regs, __siginfo_fpu_t __user *fpu)`
- `restore_fpu_state(struct pt_regs *regs, __siginfo_fpu_t __user *fpu)`
- `save_rwin_state(int wsaved, __siginfo_rwin_t __user *rwin)`
- `restore_rwin_state(__siginfo_rwin_t __user *rp)`

## Control Flow
The header has no runtime logic; it declares a compact contract. Signal-delivery code calls the save helpers when building frames, and sigreturn/context code calls the restore helpers when consuming them.

## Dependencies
- Relies on SPARC `struct pt_regs` and the signal-frame helper types `__siginfo_fpu_t` and `__siginfo_rwin_t`.
- Implemented in `sigutil_32.c` for the code subset covered here.

## Integration Points
`signal_32.c`, `signal_64.c`, and `signal32.c` all include this header to share one conceptual interface for optional FPU and register-window tails inside signal frames. It is the abstraction layer that keeps signal-frame code from open-coding SPARC window-buffer and FPU ownership details.

## Risks
The header hides architecture-specific complexity behind a very small API. That is useful, but it means callers assume the implementation correctly handles SMP versus UP FPU ownership, stack alignment, and window-buffer draining. Any divergence between declaration and implementation affects multiple signal paths at once.

## Test/Build Signals
The main build signal is successful linkage of signal code against the helper implementations. Runtime signals are indirect: if signal delivery and return can preserve FPU and register-window state, this interface is being honored correctly.

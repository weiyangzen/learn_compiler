# Research: sources/libunwind/src/ia64/siglongjmp.S

## Purpose
- This file provides the IA-64 continuation used by `siglongjmp` after unwind-driven state restoration has positioned execution at the jump target.
- Its extra responsibility compared with plain longjmp is restoring the saved signal mask before returning.

## Important APIs/Data Structures
- The important exported symbol is `_UI_siglongjmp_cont`, implemented inside `siglongjmp_continuation`.
- The continuation expects the restored signal mask in `r17`, the desired return value in `r16`, and the final continuation address in `r15`.

## Control Flow
- The routine creates a small frame, spills the saved signal mask onto the stack, calls `sigprocmask(SIG_SETMASK, ...)`, restores `rp` and `ar.pfs`, places the desired return value into `r8`, and returns to the recorded continuation.
- Because the continuation runs after the main jump target has been reconstructed, its work is limited to signal-mask restoration and final control transfer.

## Dependencies
- The file depends on the C library `sigprocmask` symbol, IA-64 calling conventions, and the surrounding siglongjmp machinery populating registers as expected.
- It also relies on the convention that the caller of `sigsetjmp()` is not a leaf procedure, so scratch-stack usage in the continuation is acceptable.

## Integration Points
- The higher-level siglongjmp implementation uses this continuation after the target frame has been restored by unwind-aware code.
- It complements `sigsetjmp.S`, which captured whether a signal mask was saved and where that mask lives inside the jump buffer.

## Risks
- The continuation is simple but tightly coupled to register-passing conventions from the caller. A mismatch there would restore the wrong mask or return to the wrong place.
- Because it calls into libc during a nonlocal jump, signal-mask semantics must match the broader runtime's expectations exactly.

## Test/Build Signals
- The build signal is successful assembly and linkage against `sigprocmask`.
- A runtime signal is that `siglongjmp` restores both control flow and the saved signal mask, not just the return value.

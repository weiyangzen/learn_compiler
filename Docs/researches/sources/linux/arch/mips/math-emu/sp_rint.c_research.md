# Research: sources/linux/arch/mips/math-emu/sp_rint.c

## Purpose
This file implements single-precision round-to-integral, returning the rounded result as another single-precision value rather than an integer.

## Important APIs/Data Structures
The exported helper is `ieee754sp_rint()`. It unpacks the source, computes residue/round/sticky/odd state from the discarded fraction, uses `ieee754_csr.rm` to choose the rounding rule, and rebuilds the final floating-point result through `ieee754sp_flong()`.

## Control Flow
After classifying the operand and rejecting signaling NaNs, the helper short-circuits NaNs, infinities, zeros, and already-integral magnitudes. Otherwise it trims the fraction according to the current exponent, applies the active rounding mode, raises `IEEE754_INEXACT` when any discarded fraction existed, then converts the rounded integer magnitude back to SP and restores the original sign bit.

## Dependencies
It depends on the common SP unpacking macros and the integer-to-SP helper used to reconstruct the rounded result. Visible compile-time dependencies include `"ieee754sp.h"`.

## Integration Points
This routine supports `rint.s`-style operations in the FPU emulator and shares the same rounding-mode state as the integer conversion helpers, but it preserves FP type on output.

## Risks
The unusual risk here is the two-step strategy: integer rounding is performed in scratch state and then converted back to SP. That must still match one-round FP semantics for integral values and preserve the source sign correctly, including negative rounded zero behavior.

## Test/Build Signals
Build signals are successful linkage against `ieee754sp_flong()` and the core headers. Runtime signals are correct inexact flag setting and correct rounded outputs across all four rounding modes.

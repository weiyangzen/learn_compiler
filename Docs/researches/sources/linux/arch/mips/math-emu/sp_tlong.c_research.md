# Research: sources/linux/arch/mips/math-emu/sp_tlong.c

## Purpose
This file converts an emulated single-precision value into a signed 64-bit integer.

## Important APIs/Data Structures
The exported routine is `ieee754sp_tlong`. Important helpers are the exploded operand macros, `ieee754_clearcx()`, and the indefinite/overflow constructors such as ``ieee754di_overflow()`` together with the shared rounding-mode bits in `ieee754_csr`.

## Control Flow
`ieee754sp_tlong` unpacks the source, rejects NaNs and infinities with `IEEE754_INVALID_OPERATION`, handles zero directly, checks the exponent against the representable integer range, then either left-shifts the mantissa for large integral magnitudes or derives round/sticky/odd bits from the discarded fraction. Final sign application happens only after range checking and rounding. The exponent cutoff is 63 bits, with a single explicit corner case allowing exactly `-0x8000000000000000` to pass without overflow.

## Dependencies
This code depends on the IEEE754 core headers, especially the CSR rounding state and the helpers that encode indefinite and overflow integer results. Visible compile-time dependencies include `"ieee754sp.h"`.

## Integration Points
These helpers are used by CP1 emulation for `cvt.w.s`, `cvt.l.s`, truncation, floor, ceil, and related integer-producing instructions that share the current rounding mode.

## Risks
The corner cases are exponent cutoffs, negative zero-ish inputs, post-rounding overflow, and the architecture-specific `nan2008` behavior for indefinite overflow return values. Any error becomes visible as wrong trap behavior or silently wrong integer conversion results.

## Test/Build Signals
Build confidence comes from clean compilation and linkage into the emulator. Runtime signals include correct invalid/inexact flag setting and correct outputs around +/-2^31 or +/-2^63 boundaries, depending on the destination width.

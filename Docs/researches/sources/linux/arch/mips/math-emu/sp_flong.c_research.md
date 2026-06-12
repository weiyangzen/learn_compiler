# Research: sources/linux/arch/mips/math-emu/sp_flong.c

## Purpose
This file converts a signed 64-bit integer into an emulated IEEE754 single-precision value.

## Important APIs/Data Structures
The exported routine is `ieee754sp_flong`. It uses constant constructors like `ieee754sp_zero()`, `ieee754sp_one()`, and `ieee754sp_ten()`, then normalizes a temporary mantissa before finishing through `ieee754sp_format()`.

## Control Flow
`ieee754sp_flong` first clears exception state and fast-paths a few common constants. It then computes sign and magnitude, preserves the most-negative input without overflowing negation, normalizes or sticky-shifts the working mantissa into the format expected by `ieee754sp_format()`, and lets the common formatter apply rounding and overflow rules. This version uses a 64-bit temporary mantissa so it can accept the full signed-long input range before narrowing to SP precision.

## Dependencies
It depends on the shared single-precision formatter and the CSR-controlled rounding/exception machinery in the core IEEE754 support. Visible compile-time dependencies include `"ieee754sp.h"`.

## Integration Points
These conversion helpers back emulated `cvt.s.w` / `cvt.s.l` style instructions and any other internal math-emu paths that need scalar integer-to-float conversion.

## Risks
The edge case is the most-negative signed value, which cannot be negated in its native width. Incorrect normalization width or missed sticky bits would break rounding near powers of two and large integer boundaries.

## Test/Build Signals
Build signals are successful compilation against the internal IEEE754 headers and linkage into the math emulator. Runtime signals are correct conversion results for corner cases such as zero, +/-1, +/-10, and the signed-width minimum.

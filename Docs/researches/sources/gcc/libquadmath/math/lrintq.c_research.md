# Research: sources/gcc/libquadmath/math/lrintq.c

## Purpose
Rounds a quad value to `long int` according to the current rounding mode, preserving the required exception semantics.

## Important APIs/Data Structures
- `long int lrintq(__float128 x)`: exported conversion routine.
- Constant `two112[2]` for rounding-via-addition.
- `nearbyintq`, `feraiseexcept`, and overflow-policy macro `FIX_FLT128_LONG_CONVERT_OVERFLOW`.

## Control Flow
- Decodes exponent, sign, and significand from the raw quad representation.
- For in-range values, rounds by adding/subtracting `two112`, then reconstructs the integer from the rounded significand and exponent.
- Near range limits, calls `nearbyintq` only to decide whether overflow should raise `FE_INVALID` or merely `FE_INEXACT`.
- For out-of-range values, it either raises `FE_INVALID` and saturates per the macro policy or falls back to a cast result.

## Dependencies
- Includes `quadmath-imp.h`.
- Calls `nearbyintq` and floating-point exception APIs.

## Integration Points
- Parallel to `llrintq` but sized for `long int`, so host ABI width matters.
- Shares the same quad-to-integer conversion family and overflow macros as other rounding files.

## Risks
- Behavior changes across 32-bit and 64-bit `long` targets are intentional and encoded explicitly.
- Exception sequencing at the overflow edge is subtle and easy to regress.

## Test/Build Signals
- Comments explain why `nearbyintq` is used in overflow cases.
- Tests should cover all rounding modes, both `long` widths when relevant, and values around `LONG_MIN` / `LONG_MAX`.

# Research: sources/gcc/libquadmath/math/llrintq.c

## Purpose
Implements rounding from `__float128` to `long long` according to the current rounding mode, while preserving the required floating-point exceptions.

## Important APIs/Data Structures
- `long long int llrintq(__float128 x)`: exported conversion routine.
- Constant `two112[2]`: used to trigger rounding through addition/subtraction.
- `nearbyintq`, `feraiseexcept`, and macros such as `FIX_FLT128_LLONG_CONVERT_OVERFLOW`.

## Control Flow
- Decodes the exponent and sign bits, then normalizes the implicit leading significand bit.
- For representable magnitudes, it rounds by adding and subtracting `two112` under the current mode and reconstructs the integer result from the rounded significand.
- Near the range limit it uses `nearbyintq` only to distinguish `FE_INEXACT` from `FE_INVALID` on overflow edges.
- For too-large inputs it either saturates based on the overflow-fix macro and raises `FE_INVALID`, or falls back to the implementation-defined cast path.

## Dependencies
- Includes `quadmath-imp.h`.
- Depends on `nearbyintq` and the platform floating-point exception machinery.

## Integration Points
- Complements `lrintq`, `lroundq`, and `llroundq`; together they provide the family of quad-to-integer conversions.
- Shared macros decide whether overflow is fixed up or left to the cast semantics.

## Risks
- Range-edge exception behavior is subtle and intentionally distinguishes invalid from inexact.
- The reconstruction logic depends on the exact quad significand layout and host `long long` width.

## Test/Build Signals
- Comments call out the overflow/exception corner cases explicitly.
- Tests should cover all rounding modes, boundary values around `LLONG_MIN`/`LLONG_MAX`, NaNs, infinities, and sub-unit magnitudes.

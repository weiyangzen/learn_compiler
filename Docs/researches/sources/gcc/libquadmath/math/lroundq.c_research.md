# Research: sources/gcc/libquadmath/math/lroundq.c

## Purpose
Rounds `__float128` to `long int` using round-away-from-zero semantics.

## Important APIs/Data Structures
- `long int lroundq(__float128 x)`: exported conversion function.
- `GET_FLT128_WORDS64` for decoding sign, exponent, and significand.
- `feraiseexcept(FE_INVALID)` and `FIX_FLT128_LONG_CONVERT_OVERFLOW`.

## Control Flow
- Extracts the sign and exponent and reconstructs the implicit leading significand bit.
- Returns `0` or `±1` directly for magnitudes below 1.
- For in-range larger values, adds the halfway increment to the significand and rebuilds the integer result.
- For out-of-range values, raises `FE_INVALID` under the configured overflow policy and may saturate; otherwise it falls back to the implementation-defined cast.

## Dependencies
- Includes `quadmath-imp.h`.
- Uses floating-point exception support when available.

## Integration Points
- Companion to `lrintq`, but with fixed round-away-from-zero semantics instead of current-mode rounding.
- Host `long` width affects the branch structure and range checks.

## Risks
- Positive overflow can manifest as a `LONG_MIN` bit pattern after reconstruction, so the explicit invalid checks are necessary.
- Simplifying the integer reconstruction would risk mis-handling sign and boundary cases.

## Test/Build Signals
- The file comment states the conversion rule clearly.
- Tests should emphasize half-way cases, sign handling, and overflow boundaries on both 32-bit and 64-bit `long` ABIs.

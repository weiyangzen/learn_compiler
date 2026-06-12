# Research: sources/gcc/libquadmath/math/roundq.c

## Purpose
Rounds a quad value to the nearest integer with halfway cases away from zero, returning the result as `__float128`.

## Important APIs/Data Structures
- `__float128 roundq(__float128 x)`: exported rounding function.
- `GET_FLT128_WORDS64` and `SET_FLT128_WORDS64`.
- Raw masks computed from the unbiased exponent `j0`.

## Control Flow
- For magnitudes below 1, it clears all fraction bits and returns either signed zero or signed one depending on whether `|x|` is at least `0.5`.
- For medium exponents where the fractional part lives in the high word, it checks integrality, adds a halfway increment, and clears the fractional mask.
- For large exponents where the fraction lives in the low word, it does the equivalent carry-aware low-word update.
- Already integral finite values return unchanged; infinities and NaNs return `x + x`.

## Dependencies
- Includes `quadmath-imp.h`.
- Uses `NO_MATH_REDIRECT`.

## Integration Points
- Complements `rintq` and `nearbyintq` by hard-wiring the round-away-from-zero tie rule.
- Reused conceptually by the integer-returning `lroundq` and `llroundq` conversions.

## Risks
- The threshold split at bit 48 versus bit 111 is specific to the quad significand layout.
- Carry handling from low-word rounding into the high word is easy to break.

## Test/Build Signals
- The implementation is bit-manipulation heavy and has no internal assertions.
- Tests should target half-way cases, already-integral values, transitions around exponent 48/111, and NaN/Inf handling.

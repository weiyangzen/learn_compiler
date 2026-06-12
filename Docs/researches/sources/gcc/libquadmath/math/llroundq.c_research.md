# Research: sources/gcc/libquadmath/math/llroundq.c

## Purpose
Rounds a quad value to `long long` using the "away from zero" rule required by `llround`.

## Important APIs/Data Structures
- `long long int llroundq(__float128 x)`: exported conversion function.
- Bit-extraction macros `GET_FLT128_WORDS64`.
- `feraiseexcept(FE_INVALID)` and `FIX_FLT128_LLONG_CONVERT_OVERFLOW`.

## Control Flow
- Extracts sign, exponent, and significand.
- For `|x| < 1`, returns `0` or `±1` depending on whether the magnitude is below or above `0.5`.
- For larger but in-range values, adds the half-ulp increment directly into the significand and reconstructs the integer.
- For out-of-range values, it raises `FE_INVALID` on configurations that compensate overflow; otherwise it falls back to the cast result.

## Dependencies
- Includes `quadmath-imp.h`.
- Uses `FE_INVALID` exception support when available.

## Integration Points
- Pairs with `lroundq` as the `long long` variant of round-away-from-zero conversion.
- Shares overflow-policy macros with `llrintq`.

## Risks
- Signed overflow boundaries are tricky, especially for positive values rounding into `LLONG_MIN` bit patterns.
- Behavior depends on target integer width and compile-time overflow-fix policy.

## Test/Build Signals
- The file comment and branches make the away-from-zero policy explicit.
- Tests should target half-integer boundaries, both signs, and overflow edges near `LLONG_MIN` and `LLONG_MAX`.

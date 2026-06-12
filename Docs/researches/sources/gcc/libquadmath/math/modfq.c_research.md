# Research: sources/gcc/libquadmath/math/modfq.c

## Purpose
Splits a quad value into integral and fractional parts without raising exceptions.

## Important APIs/Data Structures
- `__float128 modfq(__float128 x, __float128 *iptr)`: exported splitter.
- `GET_FLT128_WORDS64` and `SET_FLT128_WORDS64`: direct bit manipulation.
- Constant `one = 1.0` used to preserve NaN semantics in one branch.

## Control Flow
- Decodes the unbiased exponent `j0`.
- For `|x| < 1`, stores signed zero into `*iptr` and returns `x` as the fractional part.
- For integer values in the high-word or low-word regions, stores `x` into `*iptr` and returns signed zero.
- For mixed values, clears the fractional bits in either the high or low word to form the integral part and returns `x - *iptr`.
- For very large exponents, treats the number as integral, but preserves NaN behavior separately.

## Dependencies
- Includes `quadmath-imp.h`.

## Integration Points
- Supplies the quadmath `modf` primitive that callers can use for decomposition without separately calling floor/ceil logic.
- Shares bit-layout assumptions with the rounding and exponent-manipulation files.

## Risks
- Correct handling of NaNs and signed zero depends on the specific bit-clearing branches.
- Exponent thresholds `48` and `111` are tied to the quad significand layout and should not be treated as arbitrary.

## Test/Build Signals
- The comment explicitly says "No exception."
- Tests should cover `|x| < 1`, exact integers, fractional values with fraction in either word, huge magnitudes, NaNs, and signed zeros.

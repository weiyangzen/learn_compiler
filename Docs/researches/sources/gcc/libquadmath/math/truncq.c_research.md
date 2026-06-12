# Research: sources/gcc/libquadmath/math/truncq.c

## Purpose
This file implements quad-precision truncation toward zero, `truncq`, by directly clearing fraction bits in the IEEE-128 representation instead of using arithmetic rounding formulas.

## Important APIs/Data Structures
- `__float128 truncq (__float128 x)`: exported API.
- `GET_FLT128_WORDS64` / `SET_FLT128_WORDS64`: extract and rewrite the two 64-bit words of the binary128 value.
- Local state:
  - `j0`: unbiased exponent
  - `i0`, `i1`: high and low words
  - `sx`: sign bit mask

## Control Flow
1. Extract the raw words and sign bit.
2. Compute the unbiased exponent `j0`.
3. If `j0 < 48`:
   - for `j0 < 0`, the magnitude is less than `1`, so return signed zero;
   - otherwise clear the fractional bits from the high word and zero the low word.
4. If `48 <= j0 <= 111`, keep the high word and clear the fractional tail in the low word.
5. If `j0 > 111`, the value is already integral unless `j0 == 0x4000`, in which case it is Inf/NaN and the function returns `x + x` for propagation.
6. Return the modified value.

## Dependencies
- `quadmath-imp.h`
- IEEE-128 word macros
- `NO_MATH_REDIRECT` to avoid redirection through other math aliases

## Integration Points
- Used by `tgammaq.c` to detect integer and parity properties of negative inputs.
- More generally this is a low-level bit-manipulation primitive for libquadmath’s rounding family.

## Risks
- The implementation is tightly coupled to the binary128 layout and the choice of 48/111 bit boundaries.
- Clearing bits directly avoids floating arithmetic but makes portability dependent on the `quadmath-imp.h` word macros staying correct.
- The Inf/NaN branch must propagate payload/exception behavior through `x + x`; replacing it with `x` would subtly change semantics for signaling NaNs.

## Test/Build Signals
- Build signal: the file is self-contained if IEEE-128 word macros are defined.
- Functional signal: cover signed values in `(-1, 1)`, exact integers, numbers with fractional bits on both sides of the 48-bit split, and Inf/NaN inputs.
- Integration signal: failures are likely to surface in any caller that relies on exact integer detection, such as the negative branches of `tgammaq`.

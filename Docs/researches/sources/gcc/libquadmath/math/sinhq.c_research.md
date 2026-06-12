# Research: sources/gcc/libquadmath/math/sinhq.c

## Purpose
This file implements quad-precision hyperbolic sine, `sinhq`, using piecewise formulas chosen to minimize cancellation for small magnitudes and avoid premature overflow for large magnitudes.

## Important APIs/Data Structures
- `__float128 sinhq (__float128 x)`: exported API.
- Static thresholds/constants:
  - `one`
  - `shuge` as an overflow-triggering magnitude
  - `ovf_thresh` as `log(2 * maxdouble)` in quad precision
- `ieee854_float128 u`: used to inspect sign and exponent fields efficiently.
- Math helpers: `expm1q`, `expq`, `math_check_force_underflow`.

## Control Flow
1. Decode `x` into sign/exponent words and classify Inf/NaN early.
2. Record a signed factor `h = +/-0.5`.
3. Work with `|x|` for the main piecewise computation.
4. For `|x| <= 40`:
   - tiny values return `x` after underflow/inexact forcing;
   - values below `1` use a cancellation-aware `expm1q` formula;
   - larger values in this band use a simpler `0.5 * (t + t/(t+1))`.
5. For `40 < |x| <= log(max)` return `0.5 * expq(|x|)`.
6. For `log(max) < |x| <= ovf_thresh`, compute `expq(|x|/2)` twice to delay overflow.
7. Above the overflow threshold, return `x * shuge` to overflow with the right sign.

## Dependencies
- `quadmath-imp.h`
- `ieee854_float128`
- `expm1q`, `expq`
- `math_check_force_underflow`

## Integration Points
- Part of the libquadmath transcendental function surface.
- Shares the same bitfield-inspection style as `tanhq` and several trig entry points.
- Uses quadmath runtime helpers rather than custom kernels, so it sits higher in the stack than the trig kernel files.

## Risks
- Threshold constants are hard-coded; changing representation assumptions or porting to a non-IEEE quad backend would need review.
- Small-argument formulas are cancellation-sensitive and depend on using `expm1q` rather than `expq - 1`.
- Overflow behavior is intentionally staged; simplifying the branches could change when overflow or inexact exceptions occur.

## Test/Build Signals
- Build signal: requires quadmath support types and standard math entry points for `__float128`.
- Functional signal: tests should cover tiny inputs, the `|x| = 1` and `|x| = 40` region boundaries, large finite inputs near `ovf_thresh`, and signed infinities/NaNs.
- Numerical signal: compare against high-precision references around small arguments where cancellation is most severe.

# Research: sources/gcc/libquadmath/math/tanhq.c

## Purpose
This file implements quad-precision hyperbolic tangent, `tanhq`, using piecewise formulas that avoid cancellation near zero and saturate cleanly to `±1` for large magnitudes.

## Important APIs/Data Structures
- `__float128 tanhq (__float128 x)`: exported API.
- Static constants:
  - `one`
  - `two`
  - `tiny` used to trigger inexact in saturation paths
- `ieee854_float128 u`: local union for sign/exponent extraction.
- Math helpers: `expm1q`, `math_check_force_underflow`.

## Control Flow
1. Inspect sign and exponent from the bit representation.
2. For Inf or NaN, return expressions that yield `±1` for infinities and NaN for NaNs.
3. For `|x| < 40`:
   - return signed zero unchanged;
   - for `|x| < 2^-57`, force underflow and return `x * (1 + tiny)`;
   - for `|x| >= 1`, use `1 - 2 / (expm1q(2|x|) + 2)`;
   - otherwise use `-expm1q(-2|x|) / (expm1q(-2|x|) + 2)`.
4. For larger finite values, set `z = 1 - tiny` to raise inexact and then reapply the sign.

## Dependencies
- `quadmath-imp.h`
- `ieee854_float128`
- `expm1q`
- `math_check_force_underflow`

## Integration Points
- Sits in the same family as `sinhq`, sharing the bit-classification style and threshold-driven structure.
- Uses quadmath core arithmetic and transcendental support rather than any dedicated kernel file.

## Risks
- The infinity branches deliberately use arithmetic expressions rather than constants so exception and NaN propagation semantics match libc expectations.
- The cutoff at `|x| = 1` changes formulas for stability; moving that branch without reanalysis could increase cancellation error.
- Saturation uses `1 - tiny` rather than `1` to raise inexact for large finite inputs; that behavior is easy to accidentally lose.

## Test/Build Signals
- Build signal: requires `ieee854_float128` support and quadmath math entry points.
- Functional signal: cover signed zero, tiny inputs, values around `1` and `40`, finite large values, infinities, and NaNs.
- Numerical signal: compare against a high-precision reference around zero where `tanh(x) ~= x` and around the saturation regime where loss of significance is common.

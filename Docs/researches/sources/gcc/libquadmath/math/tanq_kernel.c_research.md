# Research: sources/gcc/libquadmath/math/tanq_kernel.c

## Purpose
This file implements `__quadmath_kernel_tanq`, the reduced-interval tangent kernel on `[-pi/4, pi/4]`. It uses a rational approximation on the main interior subrange and a `pi/4 - x` transformation near the endpoint to control error.

## Important APIs/Data Structures
- `__float128 __quadmath_kernel_tanq (__float128 x, __float128 y, int iy)`.
- Static constants:
  - `pio4hi`, `pio4lo`
  - rational-approximation coefficients `TH`, `T0..T4`, `U0..U4`
- `ieee854_float128 u, u1` for word-level truncation in reciprocal refinement.
- Helper macros from `quadmath-imp.h`: `math_check_force_underflow`.

## Control Flow
1. Inspect the magnitude of `x`.
2. For `|x| < 2^-57`, return:
   - `x` for the direct tangent path (`iy == 1`);
   - `-1/x` or `1/|x|` variants for reciprocal paths, preserving expected exceptions.
3. For `|x| >= 0.674331665...`, map the computation to `pi/4 - x`, tracking the sign separately.
4. Compute `z = x^2`, evaluate the rational approximation `r = T(z) / U(z)`, and fold in the reduction tail `y`.
5. Form `w = x + r + TH * x^3`.
6. If the endpoint transform was used, convert back with the `tan(pi/4 - y)` identity.
7. If `iy == 1`, return `w`; otherwise compute a carefully corrected `-1/w`.

## Dependencies
- `quadmath-imp.h`
- `fabsq`
- `ieee854_float128`

## Integration Points
- Called by `tanq` for both unreduced and reduced arguments.
- The reciprocal mode is how odd quadrants are handled after `pi/2` reduction.
- The file is self-contained numerically; unlike sine kernels it does not depend on `sincos_table.c`.

## Risks
- Reciprocal refinement truncates temporary words through `u1.words32.w2/w3 = 0`; edits there affect the final correction quality.
- The branch near `0.67433` is a numerical stability pivot. Wrong thresholding would increase error near `pi/4`.
- Tiny-value handling deliberately manufactures IEEE exceptions; replacing those expressions with simpler forms would alter observable behavior.

## Test/Build Signals
- Build signal: requires only quadmath support types and standard headers.
- Accuracy signal: test dense points near `0`, the `0.67433` threshold, and `pi/4`.
- Behavioral signal: validate reciprocal-mode outputs used after reduction, especially around tangent poles and very small reduced inputs.

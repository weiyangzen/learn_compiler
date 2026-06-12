# Research: sources/gcc/libquadmath/math/sinq_kernel.c

## Purpose
This file implements `__quadmath_kernel_sinq`, the reduced-domain sine kernel for quad precision. It specializes the shared trig strategy to return only sine, reducing pointer traffic compared with the paired `sincos` kernel while reusing the same table-driven decomposition idea.

## Important APIs/Data Structures
- `__float128 __quadmath_kernel_sinq(__float128 x, __float128 y, int iy)`.
- Static coefficient array `c[]` with:
  - short cosine correction coefficients `SCOS1..SCOS5`
  - main sine coefficients `SIN1..SIN8`
  - short residual sine coefficients `SSIN1..SSIN5`
- External lookup table `__sincosq_table`.
- Bit macros for exponent slicing and `SET_FLT128_WORDS64`.

## Control Flow
1. Extract magnitude bits into `tix`.
2. If `|x| < 0.1484375`:
   - tiny values force underflow/inexact behavior and return `x`;
   - otherwise evaluate the degree-17 sine polynomial directly.
3. Otherwise:
   - classify the exponent range and derive a nearby table node `h`;
   - take `x = fabsq(x)` for magnitude-domain evaluation;
   - reconstruct the signed residual `l`, using `y` only when `iy` indicates reduced input;
   - compute `sin(l)` and `cos(l) - 1` with short polynomials;
   - combine `sin(h)` and `cos(h)` from `__sincosq_table` to obtain `sin(h+l)`;
   - restore the original sign at the end.

## Dependencies
- `quadmath-imp.h`
- `__sincosq_table`
- `fabsq`
- `math_check_force_underflow`

## Integration Points
- Called by `sinq` for unreduced inputs and post-`__quadmath_rem_pio2q` reduced arguments.
- Shares table layout and residual combination formulas with `sincosq_kernel.c`.
- Expects a companion cosine kernel elsewhere for the public `sinq` wrapper’s quadrant mapping.

## Risks
- The kernel’s `iy` path mixes the sign of `ix` and the signed reduction tail `y`; subtle edits there can degrade reduced-angle accuracy.
- Table indexing is derived from bit patterns rather than simple arithmetic, so maintenance requires preserving the current encoding assumptions.
- The direct-return tiny case deliberately generates inexact for nonzero inputs; aggressive simplification could change exception behavior.

## Test/Build Signals
- Build signal: link-time dependency on `__sincosq_table`.
- Accuracy signal: validate around the `0.1484375` switchover, near `pi/4`, and with reduced arguments that have nonzero low tails.
- Behavioral signal: tiny signed inputs should round back to themselves with expected underflow/inexact semantics.

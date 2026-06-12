# Research: sources/gcc/libquadmath/math/sincosq_kernel.c

## Purpose
This file implements `__quadmath_kernel_sincosq`, the core reduced-interval evaluator for quad-precision sine and cosine on `[-pi/4, pi/4]`. It uses either direct Chebyshev-style polynomial approximations for very small arguments or a table-plus-polynomial decomposition for larger reduced arguments.

## Important APIs/Data Structures
- `void __quadmath_kernel_sincosq(__float128 x, __float128 y, __float128 *sinx, __float128 *cosx, int iy)`.
- Static coefficient array `c[]` containing:
  - short-range cosine coefficients `SCOS1..SCOS5`
  - wider-range cosine coefficients `COS1..COS8`
  - short-range sine coefficients `SSIN1..SSIN5`
  - wider-range sine coefficients `SIN1..SIN8`
- External data source: `extern const __float128 __sincosq_table[]`.
- Bit macros: `GET_FLT128_MSW64`, `SET_FLT128_WORDS64`.

## Control Flow
1. Extract the high 32 bits of the magnitude into `tix`.
2. If `|x| < 0.1484375`, evaluate:
   - tiny arguments: force underflow/inexact behavior and return `(x, 1)` directly when appropriate;
   - otherwise use degree-16/17 polynomial forms for `sin(x)` and `cos(x)`.
3. For larger reduced arguments:
   - compute an index class from exponent bits;
   - round `x` to a nearby table node `h`;
   - derive the small residual `l` from `x`, `y`, and `iy`;
   - compute `sin(l)` and `cos(l) - 1` with short polynomials;
   - combine table values for `sin(h)`/`cos(h)` with the residual terms to form `sin(h+l)` and `cos(h+l)`.
4. Reapply the original sign to sine.

## Dependencies
- `quadmath-imp.h`
- `__sincosq_table` from `sincos_table.c`
- `signbitq`, `math_check_force_underflow`
- IEEE-128 bitfield access macros

## Integration Points
- Called by `sincosq` directly for unreduced inputs and after `__quadmath_rem_pio2q` for reduced ones.
- Shares the same lookup-table contract as `__quadmath_kernel_sinq`.
- Its small-residual path assumes the caller passes a reduction tail `y` and the `iy` flag consistently with `__quadmath_rem_pio2q`.

## Risks
- The exponent/index math is compact and brittle; wrong shifts or masks would break only parts of the reduced range.
- `sinx` and `cosx` are written via pointers, so refactors must preserve alias-safety for caller patterns used by `sincosq`.
- Numerical stability depends on the exact high/low table split and on computing `l` with the right signed correction when `iy` is set.

## Test/Build Signals
- Build signal: this file relies on quadmath macros and the external table symbol; link failures would catch missing table integration.
- Accuracy signal: tests should stress the transition at `0.1484375`, values near `pi/4`, and reduced arguments with nonzero tail `y`.
- Behavioral signal: tiny-input cases should preserve expected inexact/underflow signaling and return `sin(x) ~= x`, `cos(x) ~= 1`.

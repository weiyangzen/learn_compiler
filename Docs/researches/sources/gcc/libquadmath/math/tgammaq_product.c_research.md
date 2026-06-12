# Research: sources/gcc/libquadmath/math/tgammaq_product.c

## Purpose
This file provides `__quadmath_gamma_productq`, a helper that computes a product of consecutive terms together with a first-order relative error estimate. It is used by the gamma implementation when shifting arguments into numerically favorable ranges.

## Important APIs/Data Structures
- `__float128 __quadmath_gamma_productq (__float128 x, __float128 x_eps, int n, __float128 *eps)`.
- `mul_splitq (&ret, &lo, ...)`: split multiply helper from quadmath support that exposes a low-order error term.
- `*eps`: caller-owned accumulator for the approximate relative error in the returned product.
- `SET_RESTORE_ROUNDF128 (FE_TONEAREST)`: enforces a stable rounding mode for the error model.

## Control Flow
1. Enter round-to-nearest mode.
2. Initialize `ret = x` and `*eps = x_eps / x`.
3. Loop `i = 1 .. n-1`:
   - add the first-order perturbation `x_eps / (x + i)` to `*eps`;
   - multiply the running product by `x + i` using `mul_splitq`;
   - accumulate `lo / ret` into `*eps` as an estimate of multiplication error.
4. Return the approximated product `ret`, leaving the relative correction in `*eps`.

## Dependencies
- `quadmath-imp.h`
- `mul_splitq`
- floating-point environment control

## Integration Points
- Called by `tgammaq.c` both when shrinking moderate positive arguments toward the `lgamma` band and when lifting larger arguments into the Stirling band.
- The API shape matches that usage: gamma keeps the main product in `ret` and folds `1 + eps` into the surrounding formula later.

## Risks
- The error model explicitly neglects quadratic terms in `x_eps / x`; callers must honor that precondition.
- Division by `ret` after `mul_splitq` assumes the running product does not vanish; that is valid for the gamma call sites but should remain documented.
- The helper depends on round-to-nearest for predictable error estimation; changing rounding mode control would affect accuracy.

## Test/Build Signals
- Build signal: requires `mul_splitq` support from quadmath internals.
- Functional signal: regression tests should compare the helper’s product against direct multiplication for small `n` and check that `eps` improves the surrounding gamma approximation.
- Integration signal: the most visible failures will appear in `tgammaq` around the range-adjustment bands rather than in isolated unit behavior.

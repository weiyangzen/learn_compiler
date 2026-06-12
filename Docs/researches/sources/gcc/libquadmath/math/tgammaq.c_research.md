# Research: sources/gcc/libquadmath/math/tgammaq.c

## Purpose
This file implements quad-precision gamma, `tgammaq`, including the public signed wrapper and the internal `__quadmath_gammaq_r` engine. It combines direct `lgamma`-based evaluation, product accumulation, Stirling approximation, and the reflection formula depending on the input range.

## Important APIs/Data Structures
- `__float128 tgammaq (__float128 x)`: public wrapper that applies `signgam`.
- `__float128 __quadmath_gammaq_r (__float128 x, int *signgamp)`: internal API returning magnitude plus sign separately.
- `static __float128 gammal_positive (__float128 x, int *exp2_adj)`: positive-domain worker.
- `static const __float128 gamma_coeff[]`: Bernoulli-derived coefficients used inside Stirling’s correction exponent.
- Helpers from elsewhere:
  - `__quadmath_lgammaq_r`
  - `__quadmath_gamma_productq`
  - `sinq`, `cosq`, `sqrtq`, `truncq`
  - `expq`, `expm1q`, `powq`, `logq`, `frexpq`, `scalbnq`

## Control Flow
1. `tgammaq` calls `__quadmath_gammaq_r` and applies the returned sign.
2. `__quadmath_gammaq_r` classifies:
   - zero -> divide-by-zero infinity
   - negative integers -> NaN with invalid
   - `-Inf` -> NaN
   - `+Inf` / NaN -> propagate
   - very large positive inputs -> overflow
3. Under round-to-nearest, branch on sign/range:
   - positive `x`: call `gammal_positive`, then apply stored binary exponent adjustment;
   - tiny negative `x`: return `1 / x`;
   - other negative `x`: use the reflection formula with `sin(pi x)` or `cos(pi (1/2 - frac))` depending on the fractional distance to an integer.
4. `gammal_positive` chooses among:
   - `exp(lgamma(x+1))/x` for `x < 0.5`
   - `exp(lgamma(x))` for `0.5 <= x <= 1.5`
   - range-adjusted `lgamma` plus `__quadmath_gamma_productq` for `x < 12.5`
   - Stirling approximation, possibly after shifting into `x >= 24`, for larger finite positives.
5. Final postprocessing normalizes signed overflow/underflow return values via `FLT128_MAX` or `FLT128_MIN`.

## Dependencies
- `quadmath-imp.h`
- internal helpers `__quadmath_lgammaq_r`, `__quadmath_gamma_productq`
- quadmath elementary functions
- floating-point environment macro `SET_RESTORE_ROUNDF128 (FE_TONEAREST)`

## Integration Points
- This file is the central coordinator for gamma-related functionality in this subset.
- It depends on `tgammaq_product.c` for numerically tracked products and on trig wrappers for reflection near poles.
- It also depends on `truncq` and `sqrtq`, linking this file to several other math sources in the work item.

## Risks
- Negative-domain handling is the highest-risk area: sign computation, reflection, and near-pole cancellation all interact.
- The Stirling path factors out powers of two manually through `exp2_adj`; errors there can appear only for large arguments.
- Many branches intentionally preserve exception semantics using arithmetic constructions rather than constants.

## Test/Build Signals
- Build signal: this file links against several internal quadmath symbols; unresolved references are a strong integration signal.
- Functional signal: tests should cover poles at nonpositive integers, near-pole negatives, small positives, medium positives, and large positives near overflow.
- Numerical signal: compare against a high-precision gamma reference, especially around reflection and range-adjustment transitions at `0.5`, `1.5`, `12.5`, `24`, and `1756`.

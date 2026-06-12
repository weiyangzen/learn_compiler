# Research: sources/gcc/libquadmath/math/lgammaq_product.c

## Purpose
Computes a compensated product of terms of the form `1 + t / (x + k)` minus one, for use in stable `lgamma` ratio adjustments.

## Important APIs/Data Structures
- `__float128 __quadmath_lgamma_productq(__float128 t, __float128 x, __float128 x_eps, int n)`: exported helper.
- `mul_splitq`: split-product helper used to retain high and low pieces of intermediate products.
- Accumulators `ret` and `ret_eps` track the main value and correction term.

## Control Flow
- Iterates `i` from `0` to `n - 1`, forming each factor around `xi = x + i`.
- Computes a high/low decomposition of `t / xi` and a low-order correction that also accounts for `x_eps`.
- Multiplies the running product by the new factor using split products and updates both the main accumulation and the correction accumulation.
- Returns the compensated `ret + ret_eps`.

## Dependencies
- Includes `quadmath-imp.h`.
- Depends on `mul_splitq` being available from the quadmath support layer.

## Integration Points
- Used by `lgammaq_neg.c` when shifting arguments upward before applying Stirling-style formulas.
- Encapsulates a reusable compensated-product primitive instead of open-coding it inside the negative-`lgamma` logic.

## Risks
- The correction bookkeeping assumes `x_eps / x` is small, as stated in the comment; using it outside that regime would invalidate the approximation.
- Numerical benefit depends on `mul_splitq` being exact enough on quad inputs.

## Test/Build Signals
- The file comment defines the intended algebra precisely and notes the representability assumptions on `x`.
- Tests should compare against high-precision reference products for small and moderate `n`, especially when `t` and `x_eps` are tiny.

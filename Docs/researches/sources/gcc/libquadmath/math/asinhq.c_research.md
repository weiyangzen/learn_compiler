# Research: sources/gcc/libquadmath/math/asinhq.c

## Purpose
Implements quad-precision inverse hyperbolic sine `asinhq`, choosing formulas by magnitude to preserve relative accuracy and correct sign behavior.

## Important APIs/Data Structures
- Public API: `__float128 asinhq(__float128 x)`.
- Representation helper: `ieee854_float128` and `words32` sign/exponent access.
- Math dependencies: `logq`, `log1pq`, `sqrtq`.
- Underflow helper: `math_check_force_underflow`.

## Control Flow
The function extracts sign and absolute-value class first. It returns `x+x` for NaN/Inf, returns tiny `x` directly for very small magnitudes after forcing underflow status, uses `logq(|x|)+ln2` for very large inputs, uses `logq(2|x| + 1/(sqrt(x*x+1)+|x|))` for `|x| > 2`, and otherwise computes `log1pq(|x| + x^2/(1+sqrt(1+x^2)))`, restoring the original sign at the end.

## Dependencies
Depends on `quadmath-imp.h`, quad logarithm/square-root routines, and underflow-status helpers.

## Integration Points
This is a standalone real-math API but also a building block conceptually mirrored by the complex inverse hyperbolic functions. Correct underflow signaling matters to callers that inspect floating-point exception state.

## Risks
Correctness relies on exponent cutoffs encoded in high-word constants. The main risk areas are tiny-input exception semantics, overflow in intermediate `x*x`, and preserving odd symmetry without losing NaN/Inf propagation.

## Test/Build Signals
No local tests exist. Build-time success depends on the quad helper header and the dependent math routines; runtime behavior signals underflow for tiny values and propagates special values through the explicit fast paths.

# Research: sources/gcc/libquadmath/math/hypotq.c

## Purpose
Computes `sqrtq(x*x + y*y)` with less than 1 ulp error by carefully arranging products and scaling.

## Important APIs/Data Structures
- `__float128 hypotq(__float128 x, __float128 y)`: exported hypotenuse routine.
- `GET_FLT128_MSW64`, `SET_FLT128_MSW64`, `GET_FLT128_LSW64`: exponent and mantissa inspection helpers.
- `issignalingq`, `sqrtq`, and `math_check_force_underflow_nonneg`.

## Control Flow
- Orders the inputs by magnitude so `a` is the larger absolute value.
- Returns `a + b` immediately when magnitudes differ enough that `b` cannot affect the result.
- Handles Inf/NaN cases explicitly, including signaling NaNs.
- Scales very large inputs down and very small inputs up to avoid overflow and underflow during squaring.
- Uses one of two compensated formulas depending on whether `a > 2b`, then rescales the square root result if earlier scaling occurred.

## Dependencies
- Depends on `quadmath-imp.h` for bit operations and underflow helpers.
- Calls other quadmath primitives: `issignalingq` and `sqrtq`.

## Integration Points
- Supplies a core libquadmath transcendental used by numerically sensitive code that needs overflow-safe Euclidean norms.
- Assumes `sqrtq` is already available and accurate on quad inputs.

## Risks
- The branch formulas depend on exact chopping of high words; careless modernization could reintroduce cancellation error.
- Scaling constants are large and magic-looking; changing them without re-analysis risks overflow/underflow regressions.

## Test/Build Signals
- The file header states the target error bound explicitly and explains the two compensated formulas.
- Tests should cover Inf/NaN combinations, very large and very tiny arguments, and cases where `a` and `b` are close enough for cancellation to matter.

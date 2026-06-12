# Research: sources/gcc/libquadmath/math/powq.c

## Purpose
Implements quad-precision power `x ** y` using a `log2`/`exp2` style decomposition with extensive special-case handling.

## Important APIs/Data Structures
- `__float128 powq(__float128 x, __float128 y)`: exported power function.
- `ieee854_float128` unions inspect raw exponent/significand words for both operands.
- Local coefficient arrays `LN/LD` for `log2`-like reduction and `PN/PD` for exponent reconstruction.
- Constants `bp`, `dp_h`, `dp_l`, `lg2_*`, `cp_*`, `huge`, `tiny`, `two113`.

## Control Flow
- First resolves all semantic special cases: zero exponents, unit bases, NaNs, infinities, signed zero, negative bases with non-integer exponents, and trivial exponents such as `±1`, `2`, and `0.5`.
- Determines whether `y` is an odd integer when `x < 0`, which controls the result sign and whether the operation is defined.
- For ordinary cases it normalizes `|x|`, chooses an interval near `1` or `1.5`, and computes `log2(|x|)` as a split high/low pair.
- It multiplies that split logarithm by `y`, checks the resulting exponent for overflow/underflow, then reconstructs `2^z` using a rational approximation for `exp`.
- Subnormal outputs are formed with `scalbnq` and forced-underflow evaluation, and the final sign is applied at the end.

## Dependencies
- Includes `quadmath-imp.h`.
- Calls `issignalingq`, `floorq`, `sqrtq`, `fabsq`, `scalbnq`, and `math_force_eval`.

## Integration Points
- One of the larger libquadmath transcendental kernels; many user-visible math workloads depend on its correctness.
- Reuses local quad helpers for classification and scaling instead of delegating to `logq` and `expq`.

## Risks
- The function interleaves language-mandated special cases with numerical core logic, so refactoring is easy to get wrong.
- Integer-parity detection for negative bases and overflow/underflow thresholds are especially sensitive.

## Test/Build Signals
- The header enumerates a long list of special cases and documents peak relative-error targets for the approximation kernels.
- Tests should cover every enumerated special case, values near 1, large exponents, negative bases with integral and non-integral exponents, and subnormal outputs.

# Research: sources/llvm-project/libc/src/__support/math/pow.h

## Purpose
Implements the double-precision `math::pow(double, double)` support routine by computing `2^(y * log2(x))` with extensive special-case handling and double-double arithmetic.

## Important APIs/data structures
The public API is `LIBC_INLINE double pow(double x, double y)`. `pow_internal` defines `DoubleDouble`, the `LOG2_R_DD[128]` table for log2 range reduction, and helpers `is_odd_integer(double)` and `is_integer(double)` for negative-base semantics. The main function uses `FPBits<double>`, common exponential tables `EXP_M1`/`EXP_M2`, double-double products/sums, `nearest_integer`, and `sqrt` for the `y == 1/2` fast path.

## Control flow
The function first handles signaling NaNs, zero exponents, huge exponents, infinities, zeros, base signs, `x == 1`, `y == +/-1`, `y == 1/2`, and invalid negative-base/non-integer-exponent combinations. For normal positive magnitude work, it reduces `x` into exponent and mantissa, approximates `log2(x)` with a table plus degree-6 polynomial and double-double summation, multiplies by `y`, checks overflow/underflow bounds, decomposes the exponent into integer, table, and small residual components, evaluates a degree-5 `exp2` polynomial, applies sign for odd integer exponents of negative bases, and scales the result.

## Dependencies
It includes common and exponential constants, errno/fenv macros, `CPP/bit.h`, FPUtil fenv/FPBits/PolyEval/double-double/multiply-add/nearest-integer/sqrt helpers, common/config macros, and optimization macros.

## Integration points
This header is the double `pow` implementation used by libc math. It shares logarithm-style reduction constants with other math support code and exponential lookup tables with exp/exp2 implementations. Negative-base behavior integrates through integer-detection helpers rather than a separate complex or generic layer.

## Risks
`pow` has a very large special-case surface: signed zero, infinities, NaNs, negative bases, integer parity of `y`, overflow/underflow thresholds, and errno/fenv signaling can regress independently from the core approximation. The approximation path depends on exact table reductions, double-double error bounds, and target FMA behavior.

## Test/build signals
Tests should include C standard special-case matrices for zero, signed zero, +/-infinity, NaNs, negative bases with integer/non-integer exponents, huge exponents, square-root fast path, overflow and underflow boundaries, all rounding modes, and comparison against high-precision references for random normal pairs.

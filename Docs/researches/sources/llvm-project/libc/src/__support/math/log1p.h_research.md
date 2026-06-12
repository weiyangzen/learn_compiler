# Research: sources/llvm-project/libc/src/__support/math/log1p.h

## Purpose
Implements the double-precision `math::log1p(double)` support routine, computing `log(1 + x)` with a fast double-double pass and an optional high-accuracy dyadic fallback for hard-to-round cases.

## Important APIs/data structures
The public API is `LIBC_INLINE double log1p(double x)`. Internal state lives under `math::log1p_internal`: `Float128` aliases `fputil::DyadicFloat<128>`, `R1`, `RCM1`, and `LOG_R1_DD` drive the first range reduction, `P_COEFFS` is the fast minimax polynomial, and `LOG_2`, `LOG_R1`, `S2`, `LOG_R2`, `S3`, `LOG_R3`, and `BIG_COEFFS` support the accurate pass. `log1p_accurate(int, int, fputil::DoubleDouble)` refines the fast-pass reduction using 128-bit dyadic arithmetic.

## Control flow
`log1p` first classifies large, special, and boundary inputs using `FPBits`: NaNs, infinities, `x == -1`, values below `-1`, very small inputs, and values where `1 + x` needs exact double-double handling are separated before the main algorithm. The main path forms an exact double-double representation of `1 + x`, normalizes it, picks a table index for the first reduction, computes `r * m - 1` with FMA when available or with correction constants otherwise, and evaluates a polynomial around the reduced value. When `LIBC_MATH_HAS_SKIP_ACCURATE_PASS` is not set, a Ziv-style interval test decides whether the fast result is safely rounded; otherwise it calls `log1p_accurate` for extra range reductions and a 128-bit polynomial.

## Dependencies
The header uses `common_constants.h`, `FEnvImpl.h`, `FPBits.h`, `PolyEval.h`, `double_double.h`, `dyadic_float.h`, `multiply_add.h`, integer literals, namespace/config macros, and `LIBC_UNLIKELY`. Floating-point exceptions and errno are raised through FPUtil support.

## Integration points
This is a self-contained implementation header for the double `log1p` entry point and shares constants with other logarithm code through `common_constants_internal`. It integrates with target feature macros for FMA and with the libc build option that can skip the accurate pass.

## Risks
The function is table- and bit-manipulation-heavy: off-by-one errors in the first reduction index, incorrect exact-sum assumptions, or target-specific FMA differences would directly affect correct rounding. Exceptional input handling must preserve C/POSIX requirements for `log1p(-1)`, `x < -1`, NaNs, infinities, signed zeros, and errno/fenv signaling.

## Test/build signals
Build with and without FMA and with and without `LIBC_MATH_HAS_SKIP_ACCURATE_PASS`. Tests should include exhaustive or high-density double edge cases near `0`, `-1`, powers of two, subnormal-adjacent values, hard-to-round intervals, all rounding modes, and fenv/errno assertions for domain and pole errors.

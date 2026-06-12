# Research: sources/llvm-project/libc/src/__support/math/log2.h

## Purpose
Implements the double-precision `math::log2(double)` support routine with a fast table/polynomial path and an accurate fallback for final rounding.

## Important APIs/data structures
The exported API is `LIBC_INLINE double log2(double x)`. Internals in `log2_internal` define `Float128`, `LOG2_E`, first-step `LOG_R1`, an optional `LOG2_TABLE` of `LogRR` data for additional range reductions, `BIG_COEFFS`, and `log2_accurate(int e_x, int index, double m_x)`.

## Control flow
The function handles `x == 1` immediately, then classifies subnormals, zeros, negative numbers, infinities, and NaNs using `FPBits`. Normal inputs are decomposed into exponent and mantissa, a table index is selected from leading mantissa bits, and `u = r*m - 1` is computed exactly with target-specific FMA handling. A degree-7 minimax polynomial approximates the natural-log style reduced value, the result is multiplied by `log2(e)` via double-double arithmetic, and a Ziv interval test chooses between returning the fast result or invoking `log2_accurate`.

## Dependencies
It includes `common_constants.h`, `log_range_reduction.h`, FPUtil fenv/bit/polynomial/double-double/dyadic/multiply-add utilities, integer literals, config macros, and optimization macros.

## Integration points
The header reuses common logarithm constants and the shared `log_range_reduction_internal::log_range_reduction` helper. It is built into the libc double `log2` entry point and changes behavior under FMA and accurate-pass build macros.

## Risks
The first-step table index, exact reduction assumptions, and conversion from natural-log-oriented pieces to base-2 output are precision-critical. Domain behavior for zero and negative input must keep errno/fenv semantics aligned with C math requirements.

## Test/build signals
Build/test under FMA and non-FMA targets and with accurate pass enabled. Runtime tests should stress powers of two, values near one, subnormals, maximum finite values, NaNs/infinities, negative inputs, all rounding modes, and cases that force the accurate fallback.

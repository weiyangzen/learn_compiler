# Research: sources/llvm-project/libc/src/__support/math/log10.h

## Purpose
`sources/llvm-project/libc/src/__support/math/log10.h` implements double-precision `math::log10(double x)`. It adapts the shared logarithm range-reduction machinery to base 10, adds exact-return fast cases for powers of ten, and falls back to a higher-precision path when the fast interval cannot determine rounding.

## Important APIs/Data Structures
- Exported APIs/data: `LOG10_E`, `LOG10_2`, `LOG10_TABLE`, `BIG_COEFFS`, `log10_accurate(int e_x, int index, double m_x)`, and `LIBC_INLINE double log10(double x)`.
- Uses `LogRR`, `LOG_R_DD`, `LOG_COEFFS`, and `log_range_reduction` machinery from the included logarithm support headers.
- Uses `fputil::FPBits<double>`, double-double arithmetic, `Float128`, `multiply_add`, and `polyeval`.
- Contains switch-based exact returns for selected powers of ten after the fast interval check.

## Control Flow
`log10` handles one, zero, negative finite values, infinities, NaNs, and subnormals first, mirroring C math exception behavior. For finite positive values it extracts exponent and mantissa, performs exact range reduction, evaluates a logarithm polynomial, converts the natural-log-style result to base 10 using `LOG10_E`, and checks an error interval. If the interval endpoints round equally, that result is returned. Before falling back, the function checks bit patterns for powers of ten and returns exact integer log10 values. Remaining hard cases call `log10_accurate`, which recomputes with `Float128` and base-10 constants.

## Dependencies
The header depends on shared constants, `log_range_reduction.h`, FPUtil environment/bit/polynomial/double-double/dyadic/multiply-add helpers, integer utilities, common macros, and optimization macros. The base-10 behavior is local to this file through `LOG10_E`, `LOG10_2`, `LOG10_TABLE`, and `BIG_COEFFS`.

## Integration Points
This file is the LLVM libc support implementation for double `log10`. It integrates with the same range-reduction infrastructure as `log.h` while adding base-10 exactness cases expected by callers and tests. It also participates in libc math exception/errno policy through FPUtil helpers.

## Risks
Large generated tables and constants are correctness-critical. Exact power-of-ten switches depend on precise double bit patterns and can be broken by refactors that change when they run. Fallback selection depends on conservative error intervals; too-narrow bounds risk wrong rounding, while too-wide bounds hurt performance. Special-case exception behavior must remain aligned with C math requirements.

## Test/Build Signals
Tests should include powers of ten with exact integer results, nearby values around those powers, subnormals, zeros, negative inputs, infinities, NaNs, and random finite positives compared with high-precision references. Build validation should ensure `Float128` and shared log range-reduction dependencies are available.

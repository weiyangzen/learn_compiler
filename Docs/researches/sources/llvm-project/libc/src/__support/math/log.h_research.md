# Research: sources/llvm-project/libc/src/__support/math/log.h

## Purpose
`sources/llvm-project/libc/src/__support/math/log.h` implements the double-precision natural logarithm `math::log(double x)`. It contains the range-reduction tables, high-precision constants, fast polynomial path, and accurate fallback needed for correctly rounded or tightly bounded LLVM libc `log` behavior.

## Important APIs/Data Structures
- Exported APIs/data: `LOG_2`, `LOG_TABLE`, `BIG_COEFFS`, `log_accurate(int e_x, int index, double m_x)`, and `LIBC_INLINE LIBC_CONSTEXPR double log(double x)`.
- Uses `LogRR` and `log_range_reduction` from `log_range_reduction.h` for shared logarithm reduction.
- Uses `fputil::FPBits<double>`, `Float128`, double-double helpers, `fputil::multiply_add`, and `fputil::polyeval`.
- Uses `HI_ERR` and `P_ERR` to bound the fast-path interval before deciding whether to call the accurate path.

## Control Flow
`log` first handles exact one, zeros, negative finite inputs, infinities, NaNs, and subnormals; zero raises divide-by-zero and returns negative infinity, while negative finite values raise invalid and return NaN. Normalized inputs are decomposed into exponent and mantissa, then reduced using table indexes and exact FMA formulas. The fast path evaluates a polynomial in the reduced variable, combines high and low double-double terms, and builds an error interval. If rounding the interval endpoints agrees, it returns the fast result; otherwise it calls `log_accurate`, which reuses the range-reduction state but evaluates with `Float128` and `BIG_COEFFS`.

## Dependencies
The header depends on `common_constants.h`, `log_range_reduction.h`, FPUtil environment/bit/polynomial/double-double/dyadic/multiply-add helpers, integer utilities, common macros, and optimization macros. These declared includes provide exception handling, table structures, and higher-precision arithmetic used directly by the local algorithm.

## Integration Points
This is the LLVM libc support implementation for double `log`. It shares tables and constants with related logarithm functions through the range-reduction include and uses libc namespace/config macros so public entry points can include the header. Its special-case behavior integrates with libc `errno`/floating-exception policy through FPUtil helpers.

## Risks
The algorithm is sensitive to table values, bit-field extraction, subnormal normalization, and error-bound constants. A small change can cause rare one-ulp failures only in fallback-triggering cases. Special-case paths must preserve C/POSIX expectations for zero, negative input, infinities, and NaNs, including exception raising. Because the file embeds large generated tables, review should treat data changes as algorithmic changes.

## Test/Build Signals
Tests should compare against high-precision references over normal and subnormal doubles, exact one, powers near binade boundaries, table-index boundaries, and values that force the accurate fallback. Exception tests should cover zero and negative finite inputs. Build signals include successful compilation with `Float128`, `LogRR`, and FPUtil dyadic/double-double support available.

# Research: sources/llvm-project/libc/src/__support/math/asin_utils.h

## Purpose
`asin_utils.h` provides shared constants and polynomial evaluators for double-precision `asin`, `acos`, and `asinpi`. It contains both fast approximate kernels and high-accuracy double-double/Float128 kernels.

## Important APIs/Data Structures
In `asin_internal`, it defines `DoubleDouble` and `Float128` aliases, `PI`, `PI_OVER_TWO`, and, in accurate mode, `PI_F128`, `PI_OVER_TWO_F128`, `ONE_OVER_PI_DD`, `ONE_OVER_PI_F128`, and `HALF_F128`. It exports `asin_eval` overloads for `double`, `DoubleDouble`, and `Float128`, plus `asinpi_eval` overloads. The major data tables are `ASIN_COEFFS`, `ASINPI_COEFFS`, and `ASIN_COEFFS_F128`.

## Control Flow
In skip-accurate-pass mode, evaluators use compact Estrin-style polynomial evaluation over `u` for `asin(sqrt(u))/sqrt(u)` and its `1/pi` scaled variant. In accurate mode, `asin_eval(DoubleDouble, idx, err)` computes a table index from `round(u*32)`, reduces the argument around `idx/32`, evaluates a local polynomial, and updates an error estimate for callers' Ziv tests. `asin_eval(Float128, idx)` evaluates high-precision table coefficients. `asinpi_eval` wraps the asin evaluators and multiplies by split or Float128 `1/pi`.

## Dependencies
The header depends on FPUtil polynomial evaluation, double-double arithmetic, dyadic floats, multiply-add, nearest-integer helpers, integer literals for 128-bit constants, and config macros.

## Integration Points
This is the shared kernel for `asin.h`, `acos.h`, and `asinpi.h`. It centralizes constants so complementary functions remain numerically consistent.

## Risks
The large coefficient tables are generated data and are easy to corrupt with formatting or type changes. The indexing differs between double-double (`round(u*32)`) and caller Float128 fallbacks that often recalculate with `round(u*64)`, so caller contracts must be preserved. Error estimates directly decide whether Ziv tests accept a result.

## Test/Build Signals
Signals include successful compilation of all three double-precision consumers, accuracy tests with accurate-pass enabled and disabled, and focused Ziv fallback tests. Any coefficient change should be checked with generated-table provenance or exhaustive high-precision validation.

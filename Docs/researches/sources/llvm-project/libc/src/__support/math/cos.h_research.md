# Research: sources/llvm-project/libc/src/__support/math/cos.h

## Purpose
Implements double-precision `math::cos(double x)` with fast range reduction, double-double reconstruction, and optional 128-bit accurate fallback.

## Important APIs/Data Structures
Exports `LIBC_INLINE double cos(double x)`. It uses `LargeRangeReduction`, `range_reduction_small`, sine/cosine evaluation helpers, `DoubleDouble`, `DyadicFloat<128>`, and sine table constants `SIN_K_PI_OVER_128`/`SIN_K_PI_OVER_128_F128`.

## Control Flow
The function classifies by exponent. Tiny inputs return 1 or a rounded-down 1; small/medium inputs use small range reduction; large finite inputs use large range reduction; infinities raise invalid and return NaN. It evaluates sin and cos of the reduced argument, combines with table values for k*pi/128, performs a Ziv rounding test, and if needed recomputes with float128 dyadic range reduction.

## Dependencies
Depends on range-reduction headers, `sincos_eval.h`, `FEnvImpl`, `FPBits`, `DoubleDouble`, `DyadicFloat`, `except_value_utils`, config/optimization macros, and CPU FMA feature selection.

## Integration Points
This is the standard double cos backend. It integrates with shared range-reduction and sincos table infrastructure and has a small-table build mode.

## Risks
Risk lies in range reduction for large inputs, fenv/errno behavior for infinities, table lookup sign/quadrant logic, and consistency across FMA/non-FMA and small-table builds.

## Test/Build Signals
Signals include double cos ULP suites, huge argument range-reduction tests, tiny input rounding tests, NaN/Inf invalid tests, and builds for FMA, no-FMA, small tables, and skip-accurate-pass.

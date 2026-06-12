# Research: sources/llvm-project/libc/src/__support/math/sin.h

## Purpose
`sin.h` implements the double-precision `math::sin(double x)` function for LLVM libc. It combines fast small-input handling, double-double range reduction and evaluation, and an optional Float128 accurate pass.

## Important APIs/Data Structures
The public API is `LIBC_INLINE double sin(double x)`. It uses `FPBits<double>`, `DoubleDouble`, `Float128`, `LargeRangeReduction`, `SIN_K_PI_OVER_128`, and `SIN_K_PI_OVER_128_F128`. The reduction base is multiples of `pi/128`.

## Control Flow
The function classifies the exponent, returns carefully rounded tiny-input approximations, performs small range reduction below `2^16`, handles NaN and infinity, and invokes large range reduction otherwise. It evaluates `sin(y)` and `cos(y)` with `sincos_eval`, combines them with table values for `k*pi/128`, and, unless the accurate pass is skipped, runs a Ziv test and retries with Float128 if the double-double interval is inconclusive.

## Dependencies
Dependencies include double range-reduction common code, `sincos_eval.h`, fenv support, `FPBits`, double-double and dyadic-float helpers, config and optimization macros, and the selected FMA or non-FMA large reduction header.

## Integration Points
It shares tables and evaluation kernels with `sincos.h` and the double range-reduction headers. The macro-selected large reduction path makes this function sensitive to target FMA capabilities and table-size settings.

## Risks
Correct rounding depends on the error estimate returned by `sincos_eval`, the Ziv interval test, and Float128 fallback. Tiny input handling differs for FMA and non-FMA paths to preserve directed-rounding behavior, so platform-specific tests are important.

## Test/Build Signals
Build signals are primarily compile-time: the header must remain inline, namespace-correct, and compatible with the macro gates visible in the file. Runtime confidence should come from libc math conformance tests for normal values, signed zeros, infinities, NaNs, exception flags, errno behavior, and all active rounding modes. Strong signals include MPFR-style reference comparisons across random and adversarial doubles, exact checks around tiny thresholds, infinities/NaNs, large argument reduction, and builds with accurate pass enabled and skipped.

# Research: sources/llvm-project/libc/src/__support/math/asin.h

## Purpose
`asin.h` implements inline double-precision `math::asin(double)`. It is designed for correctly rounded results unless the skip-accurate-pass configuration selects the simpler path.

## Important APIs/Data Structures
The public API is `LIBC_INLINE double asin(double x)`. The implementation uses `asin_internal` constants and evaluators from `asin_utils.h`, `FPBits<double>`, `DoubleDouble`, `DyadicFloat<128>`, `multiply_add`, and `sqrt`.

## Control Flow
For `|x| < 0.5`, tiny values use rounding-aware `x + epsilon*x` behavior, while other values evaluate `x * P(x^2)` with a double-double Ziv test and Float128 fallback. For `|x| >= 1`, exact `+-1` returns `+-pi/2`, quiet NaNs are propagated, and finite out-of-domain values raise domain/invalid and return quiet NaN. For `0.5 <= |x| < 1`, the function reduces to `pi/2 - 2*asin(sqrt((1-|x|)/2))`, computes square-root correction terms, runs a Ziv test, and falls back to Float128 if needed.

## Dependencies
It depends on `asin_utils.h`, FP environment support, `FPBits`, double-double and dyadic-float arithmetic, `multiply_add`, `sqrt`, config/optimization macros, and CPU FMA feature macros.

## Integration Points
The CMake target is `asin`. The file is the main user of `asin_utils.h` and shares range-reduction structure with `acos.h` and `asinpi.h`.

## Risks
Subnormal and tiny-input rounding behavior is subtle, particularly without FMA. The high branch near `|x| = 1` relies on square-root correction and sign restoration. Domain, NaN, and exception behavior must stay aligned with libm expectations.

## Test/Build Signals
Signals include high-precision randomized tests, exact rounding checks under all rounding modes, directed tests for subnormals, `|x|` near `0.5` and `1`, signaling/quiet NaNs, infinities, and finite out-of-range inputs. Build both FMA and non-FMA paths.

# Research: sources/llvm-project/libc/src/__support/math/asinpi.h

## Purpose
`asinpi.h` implements inline double-precision `math::asinpi(double)`, returning `asin(x) / pi`. It mirrors `asin.h` but uses scaled constants and evaluators for direct `1/pi` accuracy.

## Important APIs/Data Structures
The public API is `LIBC_INLINE double asinpi(double x)`. It uses `asin_internal::asinpi_eval`, `ONE_OVER_PI_F128`, `HALF_F128`, `FPBits<double>`, `DoubleDouble`, `DyadicFloat<128>`, `multiply_add`, and `sqrt`.

## Control Flow
For `|x| < 0.5`, exact zero returns signed zero. In accurate mode, very tiny values below an exponent threshold compute `x/pi` directly in Float128 and manually raise underflow/inexact when after-rounding tininess requires it. Other small values evaluate `x * asinpi_eval(x^2)` with a Ziv test and Float128 fallback. For exact `+-1`, it returns `+-0.5`; finite out-of-domain values raise domain/invalid. For `0.5 <= |x| < 1`, it reduces to `0.5 - 2*sqrt(u)*asinpi_eval(u)` and uses the same double-double then Float128 fallback pattern as `asin.h`.

## Dependencies
It depends on `asin_utils.h`, FP environment support, FP bit utilities, double-double and dyadic-float arithmetic, multiply-add, sqrt, config/optimization macros, and CPU FMA feature macros.

## Integration Points
The CMake target is `asinpi`. It shares `asin_utils.h` with `asin` and `acos`, but uses the `asinpi_eval` scaled evaluators and `1/pi` constants.

## Risks
The custom underflow detection for extremely small inputs is subtle and depends on rounding mode and Float128 mantissa manipulation. Scaling by `1/pi` directly avoids later division but makes coefficient and constant errors visible. Endpoint `+-0.5` must remain exact.

## Test/Build Signals
Signals include tests for tiny/subnormal inputs under every rounding mode, explicit underflow/inexact exception checks, endpoints `+-1`, values near `+-0.5`, NaNs, infinities, finite out-of-range inputs, and FMA/non-FMA builds.

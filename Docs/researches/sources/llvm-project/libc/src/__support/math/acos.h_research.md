# Research: sources/llvm-project/libc/src/__support/math/acos.h

## Purpose
`acos.h` implements inline double-precision `math::acos(double)` for LLVM libc. It targets correctly rounded behavior unless `LIBC_MATH_HAS_SKIP_ACCURATE_PASS` selects the shorter approximation path.

## Important APIs/Data Structures
The public API is `LIBC_INLINE double acos(double x)`. Internally it uses `fputil::FPBits<double>` for classification, `fputil::DoubleDouble` for extended intermediate precision, `fputil::DyadicFloat<128>` through `asin_utils.h` for fallback precision, and shared constants `PI`, `PI_OVER_TWO`, `PI_F128`, and `PI_OVER_TWO_F128` from `asin_internal`.

## Control Flow
The implementation first branches on the biased exponent. For `|x| < 0.5`, it computes `acos(x) = pi/2 - asin(x)` and uses either a simple polynomial or double-double evaluation with Ziv's accuracy test and Float128 fallback. For `|x| >= 1`, it returns `0` for `+1`, `pi` for `-1`, propagates quiet NaNs, and raises invalid/domain errors for finite out-of-range input. For `0.5 <= |x| < 1`, it reduces with `u = (1 - |x|) / 2`, evaluates `2 * asin(sqrt(u))`, and complements with `pi` for negative inputs.

## Dependencies
It depends directly on `asin_utils.h`, FP environment helpers, FP bit utilities, double-double arithmetic, dyadic floats, `multiply_add`, `sqrt`, config and optimization macros, and CPU FMA feature macros.

## Integration Points
`acos.h` is the double-precision companion to `asin.h` and reuses the same polynomial tables. Its CMake target is `acos`, and public libc `acos` entry points can include this implementation header.

## Risks
The high-accuracy path is sensitive to FMA availability, exact square-root correction terms, and Ziv error bounds. Domain handling must preserve errno and `FE_INVALID` behavior. Very small inputs also need rounding-mode-aware handling around `pi/2`.

## Test/Build Signals
Important tests include exhaustive or high-precision comparisons near `+-1`, around `|x| = 0.5`, for tiny inputs under all rounding modes, NaNs, infinities, and finite values outside `[-1, 1]`. Build signals include compiling with and without `LIBC_MATH_HAS_SKIP_ACCURATE_PASS` and with FMA feature macros toggled.

# Research: sources/llvm-project/libc/src/__support/math/cbrt.h

## Purpose
Implements correctly rounded `math::cbrt(double x)` using range reduction, Newton iterations, double-double arithmetic, and a 128-bit accurate fallback.

## Important APIs/Data Structures
Exports `LIBC_INLINE double cbrt(double x)`. Internal APIs include `cbrt_internal::initial_approximation`, `get_error`, `DoubleDouble`, `DyadicFloat<128>`, and an exponent-update lambda.

## Control Flow
The function handles zero, infinities, NaNs, and subnormal normalization, decomposes x into mantissa and exponent modulo 3, approximates a^(-2/3), multiplies by a to get cbrt(a), and updates the exponent. In accurate mode it performs Ziv tests after double-double iterations and falls back to 128-bit dyadic computation when needed.

## Dependencies
Depends on `FEnvImpl`, `FPBits`, `PolyEval`, `DoubleDouble`, `DyadicFloat`, `multiply_add`, integer literals, config, and optimization macros. FMA availability changes `get_error`.

## Integration Points
This is the double cbrt backend for libc and is independent of the float cbrt implementation except for shared fputil primitives.

## Risks
High-risk areas are subnormal scaling, exponent modulo arithmetic, Ziv-test bounds, FMA/non-FMA differences, and exact rounding at hard cases.

## Test/Build Signals
Signals include double cbrt randomized and hard-case ULP tests, subnormal/zero/NaN/Inf tests, builds with and without `LIBC_MATH_SKIP_ACCURATE_PASS`, and FMA/non-FMA builds.

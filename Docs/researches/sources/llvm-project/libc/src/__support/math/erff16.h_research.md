# Research: sources/llvm-project/libc/src/__support/math/erff16.h

## Purpose
Implements `math::erff16(float16 x)` using half-specific piecewise polynomial approximations.

## Important APIs/Data Structures
Exports `LIBC_INLINE float16 erff16(float16 x)`. It uses `ERFF16_COEFFS[32][8]`, `ExceptValues<float16, N>`, `FPBits<float16>`, and cast/multiply-add helpers.

## Control Flow
It checks exception-table values, saturates |x| >= 3 to +/-1 or handles NaN/Inf, evaluates a polynomial in float for normal inputs, clamps slight overshoots beyond [-1,1], and casts to float16.

## Dependencies
Depends on float16 macros, `FEnvImpl`, `FPBits`, `except_value_utils`, `multiply_add`, config, and optimization macros.

## Integration Points
Half error-function backend corresponding to `erff.h`; shares fputil exception and cast infrastructure.

## Risks
The number of exception entries depends on build macros, so coverage can drift. Clamping overshoot and saturation offsets are sensitive to rounding mode and half precision.

## Test/Build Signals
Signals include float16 erf tests, exception-table checks under accurate and skip-accurate builds, NaN/Inf handling, saturation tests, and interval-boundary comparisons.

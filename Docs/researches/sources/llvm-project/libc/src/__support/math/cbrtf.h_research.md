# Research: sources/llvm-project/libc/src/__support/math/cbrtf.h

## Purpose
Implements `math::cbrtf(float x)` using double intermediates, table-free exponent reduction, and polynomial approximation.

## Important APIs/Data Structures
Exports `LIBC_INLINE float cbrtf(float x)`. It uses `FPBits<float>`, `FPBits<double>`, `CBRT2[3]`, a `COEFFS[16][7]` table, and fputil multiply-add helpers.

## Control Flow
The function returns x+x for zero, infinity, or NaN, normalizes subnormals implicitly through double-style exponent handling, forms an exponent-adjusted approximation, selects coefficients by mantissa bucket, evaluates a polynomial, and performs rounding-boundary adjustment before returning a float.

## Dependencies
Depends on `FEnvImpl`, `FPBits`, `multiply_add`, config, and optimization macros.

## Integration Points
This is the float cbrt backend. `cbrtbf16.h` calls this implementation after converting bfloat16 to float.

## Risks
Rounding-boundary correction is subtle; coefficient bucket selection and exponent adjustment must stay aligned. Special-value behavior relies on `x + x` propagation.

## Test/Build Signals
Signals include float cbrt ULP tests, subnormal tests, NaN/Inf/zero propagation, and bfloat16 wrapper tests through `cbrtbf16.h`.

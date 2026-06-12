# Research: sources/llvm-project/libc/src/__support/math/atan2f128.h

## Purpose
Implements `math::atan2f128(float128 y, float128 x)` using dyadic 128-bit arithmetic and shared arctangent tables.

## Important APIs/Data Structures
Main API is `LIBC_INLINE float128 atan2f128(float128 y, float128 x)`. It uses `DyadicFloat<128>` constants for zero, signed zero, pi, pi/2, pi/4, and 3pi/4, plus `CONST_ADJ` and `EXCEPTS` quadrant tables.

## Control Flow
The routine classifies operands with `FPBits<float128>`, returns quiet NaN for NaN inputs, handles zero/infinity axes through the exception table, and returns a constant for huge exponent differences. Normal inputs are reduced by multiplying the numerator by 64 at the integer-bit level, selecting a table index, forming a dyadic residual, evaluating `atan_eval`, adding the table/quadrant term, applying the sign, and casting back to `float128`.

## Dependencies
Depends on `float128`, `atan_utils.h`, `FPBits`, `DyadicFloat`, `nearest_integer`, `uint128`, integer literals, and config/optimization macros.

## Integration Points
This header is the quad-precision atan2 backend and reuses the float128 tables in `atan_utils.h`. It is likely selected by public `atan2f128` wrappers on targets with `float128` support.

## Risks
Risks include dyadic exponent normalization, sign handling when converting `Float128` constants back to `float128`, missing signaling-NaN exception behavior compared with double, and exactness near pi/4 and axis cases.

## Test/Build Signals
Signals include float128-enabled builds, NaN/Inf/zero quadrant tests, large exponent-difference cases, and comparisons against MPFR or another high-precision reference.

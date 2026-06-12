# Research: sources/llvm-project/libc/src/__support/math/erff.h

## Purpose
Implements `math::erff(float x)` using piecewise polynomial approximations of erf(x)/x.

## Important APIs/Data Structures
Exports `LIBC_INLINE float erff(float x)`. It uses `COEFFS[32][8]`, `FPBits<float>`, exceptional masks/rounding nudges, and `multiply_add`.

## Control Flow
The routine saturates |x| >= 4 to +/-1 with tiny directed offsets for finite values, propagates/quiet NaNs, applies a small set of exact exceptional corrections when accurate pass is enabled, preserves zero, selects an interval by adding 8 to the absolute bit pattern, evaluates an even polynomial in x^2, and multiplies by x.

## Dependencies
Depends on `FPBits`, `except_value_utils`, `multiply_add`, config, and optimization macros.

## Integration Points
Float error-function backend. `erff16.h` uses a similar interval-polynomial design but with half-specific tables.

## Risks
Exceptional rounded inputs, saturation offsets, and interval-index computation by bit trick are the primary risks. Skip-accurate-pass changes behavior by omitting exceptions.

## Test/Build Signals
Signals include float erf ULP tests, exact exceptional bit patterns, saturation region tests, NaNs/Infs/zero, and skip-accurate-pass builds.

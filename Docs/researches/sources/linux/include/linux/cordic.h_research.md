# Research: sources/linux/include/linux/cordic.h

## Purpose
Declares a fixed-point CORDIC helper for calculating sine/cosine-like I/Q coordinates from an angle.

## Important APIs/Data Structures
Constants include `CORDIC_ANGLE_GEN`, `CORDIC_PRECISION_SHIFT`, and `CORDIC_NUM_ITER`. Conversion macros `CORDIC_FIXED()` and `CORDIC_FLOAT()` move between integer and 16-bit fixed-point representation. `struct cordic_iq` stores `s32 i` and `s32 q` components. `cordic_calc_iq(s32 theta)` returns scaled cosine/sine coordinates for an angle.

## Control Flow
Callers pass an angle in degrees. The implementation, outside this header, normalizes angles outside the documented -180 to +180 range and iteratively computes the fixed-point coordinate using the CORDIC algorithm.

## Dependencies
The header depends only on `linux/types.h` for fixed-width signed integer types.

## Integration Points
Drivers or signal-processing code can use the helper when they need trigonometric coordinates without floating point. The fixed-point scale is part of the caller contract.

## Risks
Callers must handle fixed-point scaling and rounding correctly. Large or unexpected angles depend on implementation normalization. Any change to precision constants changes numerical results and may affect hardware programming expectations.

## Test/Build Signals
Build users without floating-point dependencies. Runtime tests should compare known angles such as 0, 90, -90, 180, and out-of-range normalized values against expected fixed-point sine/cosine tolerances.

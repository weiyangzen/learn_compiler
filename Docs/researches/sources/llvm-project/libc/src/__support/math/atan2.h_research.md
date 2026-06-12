# Research: sources/llvm-project/libc/src/__support/math/atan2.h

## Purpose
Implements the double-precision `math::atan2(double y, double x)` support routine with quadrant-aware results in [-pi, pi]. It uses double-double constants and reduction tables from `atan_utils.h` to preserve final rounding around axis, infinity, and large exponent-ratio cases.

## Important APIs/Data Structures
Main API is `LIBC_INLINE double atan2(double y, double x)`. Important data includes `DoubleDouble` constants for zero, pi, pi/2, pi/4, 3pi/4, `CONST_ADJ[2][2][2]` for quadrant correction, and `EXCEPTS[3][3][2]` for zero/infinity axis combinations.

## Control Flow
The function classifies sign and exponent of both arguments, handles NaNs with invalid raising for signaling NaNs, maps zeros and infinities through the exception table, rescales extreme exponent ranges, then computes `atan(min/max)` after reducing the ratio by a 1/64 grid. Large exponent differences return the quadrant constant directly. The normal path evaluates a double-double arctangent residual, adds the table constant, applies the final sign, and returns `hi + lo`.

## Dependencies
Depends on `atan_utils.h`, `FPBits`, `FEnvImpl`, double-double helpers, `multiply_add`, `nearest_integer`, and optimization/config macros.

## Integration Points
This header supplies the inline backend used by LLVM libc `atan2` entry points. It integrates with `atan_utils.h` tables shared by double and float128 inverse trig paths and with fputil exception/rounding helpers.

## Risks
Correctness risk is concentrated in signed zero/infinity quadrant tables, rescaling of very tiny or huge arguments, and cancellation when the residual is near a rounding boundary. Any change to `ATAN_I` table shape or `DoubleDouble` arithmetic can shift last-bit behavior.

## Test/Build Signals
Build signals are header-only compilation under LLVM libc macros and availability of `FPBits`/double-double operations. Test signals should include NaN signaling, all signed-zero axis combinations, infinities, huge exponent gaps, subnormals, and near-boundary random comparisons against high-precision atan2.

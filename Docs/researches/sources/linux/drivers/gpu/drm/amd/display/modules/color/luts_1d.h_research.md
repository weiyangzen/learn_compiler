# Research: sources/linux/drivers/gpu/drm/amd/display/modules/color/luts_1d.h

## Purpose
Defines compact structures for programming or representing 1D LUT parameters and results in the AMD display color module.

## Important APIs/data structures
`struct point_config` stores custom floating X, Y, and slope fields. `struct lut_point` stores RGB values and RGB deltas. `struct pwl_1dlut_parameter` contains 34 gamma curve points, two point configs, 256 resulting LUT points, and a hardware point count.

## Control flow
The header contains no functions. It provides data layout for code that builds or consumes piecewise-linear 1D LUT programming parameters.

## Dependencies
Includes `hw_shared.h` for `struct gamma_curve` and related hardware shared color types.

## Integration points
Used by color programming paths that need to pass LUT curves, endpoint configuration, and interpolated RGB/delta results to hardware-specific logic.

## Risks
Array sizes are fixed and imply hardware or firmware expectations. Producers must not exceed 34 curve points or 256 result points. The header uses a C++-style trailing comment on `#endif`, but otherwise remains C-compatible.

## Test/build signals
Build signals validate `hw_shared.h` availability. Runtime validation should compare generated LUT point values and deltas against expected hardware programming for 1D LUT curves.

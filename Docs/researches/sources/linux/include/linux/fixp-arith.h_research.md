# Research: sources/linux/include/linux/fixp-arith.h

## Purpose
This header provides small fixed-point arithmetic helpers, mainly sine/cosine lookup and interpolation routines that avoid floating-point use in kernel code.

## Important APIs/Data Structures
- `sin_table[]` stores 0-90 degree sine values scaled to the signed 32-bit range.
- `__fixp_sin32()` computes sine for normalized 0-360 degree inputs using symmetry.
- `fixp_sin32()` normalizes arbitrary signed degree inputs.
- `fixp_cos32()`, `fixp_sin16()`, and `fixp_cos16()` derive cosine and 16-bit scaled variants.
- `fixp_sin32_rad()` computes sine for radian-like units where `twopi` defines the full turn and performs linear interpolation.
- `fixp_cos32_rad()` derives cosine from a quarter-turn offset.
- `fixp_linear_interpolate()` interpolates an integer `y` value between two known points.

## Control Flow
Degree-based sine normalizes an angle, folds it into the first quadrant, looks up the table, and reapplies sign. Radian-style sine converts the scaled angle into degrees, reads adjacent table values, interpolates by the fractional remainder, and returns the scaled result.

## Dependencies
The file depends on bug handling, 64-bit division helpers, and Linux types. `fixp_sin32_rad()` uses `BUG_ON(twopi > 1 << 18)` to prevent overflow.

## Integration Points
It serves kernel subsystems needing approximate trigonometry or linear interpolation without enabling FPU use.

## Risks
The table has one-degree granularity, so degree functions are approximate and 16-bit variants lose precision. `fixp_sin32_rad()` can trigger `BUG_ON()` for oversized `twopi`, so callers must validate scale. Integer interpolation can overflow if `(y1 - y0) * (x - x0)` exceeds `int`.

## Test/Build Signals
Compile-time signals are inline users building without floating-point dependencies. Runtime tests should compare known angles, negative/large angle normalization, radian interpolation at selected `twopi` values, and boundary cases for identical points in `fixp_linear_interpolate()`.

# Research: sources/linux/drivers/gpu/drm/imx/dc/dc-fu.h

## Purpose
This header declares the common i.MX8 DC fetch-unit abstraction used by FetchLayer, FetchWarp, and plane programming.

## Important APIs/Data Structures
- Register field macros for fetch-unit static control, color component bits/shifts, layer property, frame dimensions, and control fields.
- Enums for YUV conversion, input select, raster mode, fetch-unit IDs, and fractional layers.
- `struct dc_fu_ops`: operation table for block-specific fetch-unit behavior.
- `struct dc_fu`: common fetch-unit state, regmaps, register offset arrays, ID/link/name, ops, and attached layer blend.
- Shared helper prototypes for pixel format bits/shifts, shadow-load stickiness, source BPP, common init, and ops lookup.

## Control Flow
Concrete fetch-unit drivers initialize `struct dc_fu`, populate register offsets and ops, then plane code uses the ops table without knowing whether the unit is FetchLayer or FetchWarp.

## Dependencies
- Linux bitfield, bits, regmap, and type headers.
- DRM fourcc format metadata.
- `dc-pe.h` for link IDs and layer blend declarations.

## Integration Points
- `dc-plane.c` programs fetch units through this API during atomic updates.
- `dc-fl.c` and `dc-fw.c` provide concrete implementations by extending common ops.
- `dc-pe.c` runtime resume calls each fetch unit's `init` callback.

## Risks
- Register offset arrays must be filled for every `dc_fu_frac` before common helpers are used.
- Ops table entries may be NULL if a concrete driver forgets to install required callbacks.
- The abstraction currently supports a narrow format set.

## Test/Build Signals
- Compile-time coverage catches struct/prototype mismatches.
- Runtime plane updates exercise the ops table and register offsets.

# Research: sources/linux/drivers/gpu/drm/sun4i/sun4i_frontend.h

## Purpose
`sun4i_frontend.h` defines the register interface, data structures, OF match export, coefficients, and helper prototypes for the Allwinner display frontend.

## Important APIs/Data Structures
The header defines registers for enable/frame control, bypass, buffer addresses, tiled buffer offsets, strides, input/output formats, CSC coefficients, channel sizes, scale factors, phases, and FIR coefficients. `struct sun4i_frontend_data` stores feature flags and channel phase values. `struct sun4i_frontend` stores list linkage, device/node, clocks, regmap, reset, and match data. It exports `sun4i_frontend_of_table`, `sunxi_bt601_yuv2rgb_coef`, and all frontend update/lifecycle helpers.

## Control Flow
Backend code uses the format support helper during atomic check, then programs buffers, formats, coordinates, and enables the frontend during plane update. Component bind code fills `struct sun4i_frontend` and places it in the driver's frontend list.

## Dependencies
The header depends on Linux list and OF match declarations, plus DRM plane types through forward declarations. It is part of the legacy sun4i backend/frontend path.

## Integration Points
The register macros are consumed by `sun4i_frontend.c`, while backend code consumes the prototypes and coefficient export. OF match data is used by the DRM master to decide whether a frontend node is supported.

## Risks
The tiled stride macro encodes hardware-specific 32x32 tile assumptions. Input format, mode, and sequence macros must match DRM format helper decisions or the frontend will interpret buffers incorrectly.

## Test/Build Signals
Compile-time validation comes from frontend and backend objects. Runtime validation includes correct scaler coefficient loading, buffer addressing, CSC output, and successful frontend node matching in component traversal.

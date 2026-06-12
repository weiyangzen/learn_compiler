# Research: sources/linux/drivers/gpu/drm/imx/dc/dc-fu.c

## Purpose
This file provides shared fetch-unit helpers for i.MX8 DC FetchLayer and FetchWarp blocks, covering pixel format mapping, buffer attributes, source enable/disable, burst settings, clipping defaults, and layer blend linkage.

## Important APIs/Data Structures
- `dc_fu_common_ops`: common operations used by FetchLayer and FetchWarp.
- Pixel format table for `DRM_FORMAT_XRGB8888` component bits and shifts.
- Helpers for shadow-load request stickiness, bits-per-pixel, common hardware initialization, and operation lookup.
- Register field helpers for static control, burst buffer management, source attributes, dimensions, offsets, clip windows, and layer properties.

## Control Flow
Specific fetch-unit drivers copy `dc_fu_common_ops` and fill block-specific `init`, `set_fmt`, and `set_framedimensions` callbacks. Plane atomic update retrieves ops with `dc_fu_get_ops()` and programs the fetch unit. Common init disables auto-update, enables shadowing, sets display line mode, configures buffers, resets offsets/clip windows, disables all source buffers, and clears pixel blend state.

## Dependencies
- Linux bitfield, bitops, bits, and math helpers.
- DRM fourcc format IDs.
- `dc-fu.h` for structures and register constants.
- `dc-pe.h` for layer blend helpers and clock/mode enums.

## Integration Points
- Used by `dc-fl.c`, `dc-fw.c`, and `dc-plane.c`.
- Source-buffer disable also disables and neutralizes the attached layer blend.
- Format helpers are shared by FetchLayer and FetchWarp format callbacks.

## Risks
- Unsupported pixel formats leave bits/shifts unchanged at caller-provided values, so callers must restrict formats.
- Burst length is derived from base-address alignment and capped; unusual addresses can affect performance.
- Disabling a source buffer mutates the stored layer blend if one is attached.

## Test/Build Signals
- Plane format list currently restricts use to XRGB8888.
- Runtime plane updates validate address and pitch before invoking these helpers.

# Research: sources/linux/drivers/gpu/drm/imx/dc/dc-fl.c

## Purpose
This file implements the FetchLayer display fetch unit, which reads framebuffer pixels for the content stream.

## Important APIs/Data Structures
- `struct dc_fl` wraps a generic `struct dc_fu`.
- Fetch unit register offset macros for base address, source attributes, dimensions, color component layout, offsets, clip window, constant color, layer property, and frame dimensions.
- FetchLayer-specific operations install format and frame-dimension programming on top of `dc_fu_common_ops`.

## Control Flow
Probe registers a component. Bind maps the config resource, creates a regmap, derives instance ID, fills per-fraction register offset arrays, sets link/id/name, installs ops, and stores the fetch unit in `dc_drm->fu_disp`. Runtime init through pixel-engine resume calls `dc_fl_init()`, which runs common hardware init and makes shadow-load requests sticky.

## Dependencies
- Linux component, platform resource, regmap, and DRM fourcc format metadata.
- Shared fetch-unit helpers in `dc-fu.c` and declarations in `dc-fu.h`.
- `dc-drv.h` for aggregate storage and ID lookup.

## Integration Points
- Primary plane index 0 uses this fetch unit through `dc_plane_init()`.
- Plane atomic update calls the installed ops to program framebuffer address, stride, format, dimensions, and enable source buffer.
- Layer blend selects the fetch unit link ID as secondary input.

## Risks
- Only formats described by `dc_fu_get_pixel_format_bits/shifts()` are programmed correctly.
- Instance mapping currently recognizes a single FetchLayer resource.
- Register offset arrays must match hardware fraction layout.

## Test/Build Signals
- Component bind catches missing `cfg` resource or unknown instance base.
- Plane atomic update validates framebuffer alignment/pitch before programming this unit.

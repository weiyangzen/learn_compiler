# Research: sources/linux/drivers/gpu/drm/imx/dc/dc-cf.c

## Purpose
This file implements the i.MX8 DC Constant Frame component, which generates fixed-color frames for content and safety streams.

## Important APIs/Data Structures
- `struct dc_cf` from `dc-pe.h` stores the config regmap and link ID.
- Public helpers: `dc_cf_get_link_id()`, `dc_cf_framedimensions()`, `dc_cf_constantcolor_black()`, `dc_cf_constantcolor_blue()`, and `dc_cf_init()`.
- Register definitions for `STATICCONTROL`, `FRAMEDIMENSIONS`, and `CONSTANTCOLOR`.
- `dc_cf_info` maps resource base addresses to hardware instance IDs.

## Control Flow
Probe registers a component. Bind allocates `dc_cf`, maps the `cfg` resource, creates a regmap, derives the instance ID from MMIO base, assigns a link ID, and stores the pointer in either content or safety arrays in `dc_drm_device`. Runtime initialization enables shadowing, while CRTC enable paths set dimensions and black/blue colors.

## Dependencies
- Linux component framework, platform resources, and regmap.
- `dc-drv.h` for the aggregate DRM device and subdevice ID helper.
- `dc-pe.h` for link IDs, `SHDEN`, and `struct dc_cf`.

## Integration Points
- Content constant frames provide black background when no plane is active.
- Safety constant frames provide the safety stream color.
- External destination and layer blend units select constant-frame link IDs.

## Risks
- Instance identification relies on exact physical resource start addresses.
- Only black and blue helper colors are implemented; broader color support would require extending the API.
- Incorrect frame dimensions can produce mismatched stream geometry.

## Test/Build Signals
- Component bind errors surface on missing resources, regmap failures, or unknown base addresses.
- Display enable exercises color and dimensions through CRTC paths.

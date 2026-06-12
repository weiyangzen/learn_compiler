# Research: sources/linux/drivers/gpu/drm/imx/dc/dc-tc.c

## Purpose
This file implements the Timing Controller component, setting bypass/default control state and mapping output bits to the expected 30-bit RGB bus format.

## Important APIs/Data Structures
- `struct dc_tc` from `dc-de.h` stores device and regmap.
- `dc_tc_init()` writes `TCON_CTRL` reset/default value and bulk-writes MAPBIT registers.
- `dc_tc_mapbit` encodes BGR-to-RGB 10-bit channel mapping.
- `dc_tc_info` maps resource base addresses to display IDs.

## Control Flow
Probe registers a component. Bind maps the timing-controller resource, creates a regmap, derives display ID, and stores the pointer in `dc_drm_device`. Display-engine runtime resume calls `dc_tc_init()` to reset control and configure output mapping.

## Dependencies
- Linux component, platform resources, regmap, and module infrastructure.
- Local driver and display-engine headers.

## Integration Points
- `dc_de_post_bind()` attaches timing controllers to display engines.
- `dc_kms_init_encoder_per_crtc()` uses the timing controller device node to find the downstream DRM bridge.
- Display output format is fixed to the bridge-facing RGB101010-style mapping described in the comment.

## Risks
- Hard-coded bit mapping assumes the first bridge expects 30-bit RGB.
- Resource-start mapping must match device tree for both displays.
- No runtime format negotiation is implemented here.

## Test/Build Signals
- Bind failures expose MMIO/regmap/ID issues.
- Display bring-up through a bridge validates bit mapping and bypass mode.

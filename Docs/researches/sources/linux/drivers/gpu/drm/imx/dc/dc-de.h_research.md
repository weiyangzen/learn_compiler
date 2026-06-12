# Research: sources/linux/drivers/gpu/drm/imx/dc/dc-de.h

## Purpose
This header declares i.MX8 DC display-engine structures and frame generator/timing controller helper APIs.

## Important APIs/Data Structures
- Constants: `DC_DISPLAYS`, `DC_FRAMEGEN_MAX_FRAME_INDEX`, and `DC_FRAMEGEN_MAX_CLOCK_KHZ`.
- `struct dc_fg`: frame generator device, regmap, and display clock.
- `struct dc_tc`: timing controller device and regmap.
- `struct dc_de`: display engine top registers, child blocks, and IRQs.
- Frame generator APIs for mode programming, enable/disable, shadow trigger, counters, FIFO/sync status, clock control, and mode validation.
- `dc_tc_init()` for timing controller setup.

## Control Flow
The header exposes the operations used by CRTC and display-engine runtime resume. Implementations live in `dc-fg.c`, `dc-tc.c`, and `dc-de.c`.

## Dependencies
- Linux clock, device, and regmap types.
- DRM display mode types.

## Integration Points
- `dc-crtc.c` uses frame generator APIs for atomic enable, disable, flush diagnostics, vblank counter, and scanout position.
- `dc-kms.c` uses `DC_DISPLAYS` and frame generator limits for mode config.
- `dc-drv.h` embeds display-engine pointers in `dc_drm_device`.

## Risks
- Header constants define global display count and frame counter width; driver code assumes exactly two displays.
- Public frame generator helpers must only be called when runtime PM and clocks are in the right state.

## Test/Build Signals
- Compile-time coverage catches prototype mismatches across display-engine files.
- Runtime display mode validation checks clock limits through these APIs.

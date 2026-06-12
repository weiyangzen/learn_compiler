# Research: sources/linux/drivers/gpu/drm/sprd/sprd_dsi.h

## Purpose
Declares the Unisoc DSI host data structures, enums, and D-PHY helper prototypes shared between DSI and PLL code.

## Important APIs/data structures
Defines `dsi_work_mode`, `video_burst_mode`, `dsi_color_coding`, `pll_timing`, `dphy_pll`, `dsi_context`, and `sprd_dsi`. Also declares `dphy_pll_config()` and `dphy_timing_config()`.

## Control flow
`sprd_dsi.c` fills `dsi_context` from platform resources and attached MIPI DSI device parameters, then passes it to PLL/timing helpers. The `encoder_to_dsi()` macro maps DRM encoder callbacks back to the DSI object.

## Dependencies
Includes OF/device/regmap/videomode headers and DRM bridge, connector, encoder, MIPI DSI, panel, and print headers.

## Integration points
Used by `sprd_dsi.c`, `sprd_dpu.c`, and `megacores_pll.c` to share host/PHY state and public DPU-DSI coordination types.

## Risks
Many timing fields are raw nanosecond or register-derived values with no validation in the header. `dphy_pll.freq` depends on the attached slave's `hs_rate` being populated.

## Test/build signals
Compile coverage comes from DSI, DPU, and PLL objects. Runtime validation is successful encoder enable and D-PHY lock.

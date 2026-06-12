# Research: sources/linux/drivers/gpu/drm/sun4i/sun4i_rgb.c

## Purpose
This file implements the parallel RGB encoder path for TCON channel 0, including panel/bridge discovery, connector mode retrieval, mode validation, and panel power sequencing.

## Important APIs/Data Structures
- `struct sun4i_rgb` stores the connector, encoder, TCON pointer, panel, and bridge.
- `sun4i_rgb_init()` creates the DRM encoder and panel connector or bridge attachment.
- `sun4i_rgb_mode_valid()` validates timing register limits and clock rounding tolerance.
- Connector helper `sun4i_rgb_get_modes()` gets panel modes.

## Control Flow
Initialization looks for a panel or bridge on TCON output port 1. If none exists, RGB is disabled without failing bind. The encoder is initialized as `DRM_MODE_ENCODER_NONE` and restricted to the TCON CRTC. Panel outputs get a connector; bridge outputs are attached to the encoder. Enable/disable callbacks prepare/enable and disable/unprepare the panel.

## Dependencies
The code depends on DRM bridge/panel/of helpers, simple encoder, atomic connector helpers, clock rounding on `tcon->dclk`, and media timing limits encoded in TCON registers.

## Integration Points
`sun4i_tcon_bind()` calls this for channel 0 outputs that are not LVDS. `sun4i_tcon_mode_set()` later recognizes `DRM_MODE_ENCODER_NONE` as RGB and programs TCON0 RGB timing and pin polarity.

## Risks
Mode validation skips clock-rate checks for panels and only applies tolerance checks for bridge outputs. The function mutates `tcon->dclk_min_div` and `dclk_max_div` while validating bridge modes, so future call sites must preserve that expectation. Register width checks reject modes exceeding TCON field limits.

## Test/Build Signals
Build signal is successful export of `sun4i_rgb_init()`. Runtime signals include connector modes from a panel, bridge attach success, accepted common panel timings, and correct TCON0 RGB pin output.

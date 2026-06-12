# Research: sources/linux/drivers/gpu/drm/sun4i/sun4i_tv.c

## Purpose
This file implements the Allwinner A10 composite TV encoder component. It exposes a DRM TVDAC encoder and composite connector, supports NTSC/PAL TV mode properties, and programs analog video encoder registers.

## Important APIs/Data Structures
- `struct tv_mode` and related level/gain/burst/resync structs encode NTSC/PAL register presets.
- `struct sun4i_tv` stores connector, encoder, clock, regmap, reset, and driver state.
- `sun4i_tv_enable()` programs DAC mapping, video standard, chroma, porch, level, burst, gain, VBI, resync, and enables color correction.
- `sun4i_tv_disable()` disables the encoder and engine color correction.
- Component hooks `sun4i_tv_bind()` and `sun4i_tv_unbind()` manage DRM object creation and clocks/resets.

## Control Flow
Probe registers a component. Bind maps registers, creates regmap, deasserts reset, enables the TV encoder clock, creates a TVDAC encoder, determines possible CRTCs from DT, creates a composite connector, creates TV mode properties, and defaults to NTSC. Atomic enable selects the requested connector TV mode and writes the full register sequence before enabling output.

## Dependencies
The code depends on Linux component, clk, reset, regmap, OF, and DRM atomic, connector TV, simple encoder, and probe-helper APIs. It calls local CRTC and `sunxi_engine` color-correction hooks.

## Integration Points
The TV encoder connects to TCON channel 1 through `drm_of_find_possible_crtcs()` and is programmed by TCON as `DRM_MODE_ENCODER_TVDAC`.

## Risks
Register values are largely standard-specific constants with limited validation beyond TV mode selection. Only NTSC and PAL are supported. Color correction is enabled/disabled at the engine level, so interactions with other outputs or shared engine state must be considered.

## Test/Build Signals
Build signal is successful `sun4i-tve` module compilation. Runtime signals include composite connector creation, NTSC/PAL property switching, valid interlaced modes, enabled clock/reset, and visible composite output.

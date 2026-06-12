# Research: sources/linux/drivers/gpu/drm/msm/disp/mdp4/mdp4_lcdc_encoder.c

## Purpose
`mdp4_lcdc_encoder.c` implements the MDP4 LCDC/LVDS encoder path, including panel timing registers, LVDS PHY lane mux setup, clock/regulator control, and mode validation.

## Important APIs/Data Structures
`struct mdp4_lcdc_encoder` embeds `drm_encoder`, stores panel pointer, LCDC clock, pixel clock, three regulators, enable state, and border color. Public construction is `mdp4_lcdc_encoder_init()`.

## Control Flow
Mode set computes LCDC hsync/vsync timing from the adjusted mode, records pixel clock, handles sync polarity, and programs timing/underflow registers. Enable builds DMA output config, optionally aligns pack LSB through a device-tree property, routes CRTC to `INTF_LCDC_DTV`, enables regulators, sets/enables LCDC clock, programs LVDS PHY, enables LCDC, and marks enabled. Disable clears enable, waits for primary vsync to latch, disables clock/regulators, and marks disabled. Mode validation requires exact rounded LCDC clock match.

## Dependencies
It depends on `mdp4_kms.h`, DRM encoder helpers, clock APIs, regulator bulk APIs, OF property reads, and MDP4 LVDS/LCDC register macros.

## Integration Points
`mdp4_kms.c` creates this encoder when a bridge/panel exists and attaches it through DRM bridge connector helpers. `mdp4_lvds_pll.c` supplies `mdp4_get_lcdc_clock()`. The encoder programs CRTC routing through `mdp4_crtc_set_config()` and `mdp4_crtc_set_intf()`.

## Risks
LVDS PHY setup has hard-coded assumptions: default 18 bpp, one channel, no channel swap, and TODOs for panel-derived values. Clock enable/regulator errors are logged but not always fatal after partial progress. Exact clock validation can reject modes with tolerable rounding.

## Test/Build Signals
Runtime signals include successful regulator acquisition/enabling, LCDC clock exact rate support, valid bridge connector attachment, and stable display without primary underflow. Build coverage must include `mdp4_get_lcdc_clock()` from the LVDS PLL file.

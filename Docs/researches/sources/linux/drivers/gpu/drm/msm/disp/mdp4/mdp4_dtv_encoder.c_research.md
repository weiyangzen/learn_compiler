# Research: sources/linux/drivers/gpu/drm/msm/disp/mdp4/mdp4_dtv_encoder.c

## Purpose
`mdp4_dtv_encoder.c` implements the MDP4 TMDS/DTV encoder used for HDMI-style external output.

## Important APIs/Data Structures
`struct mdp4_dtv_encoder` embeds `drm_encoder`, stores HDMI and TV/MDP clocks, the pixel clock, enable state, and a border color field. Public APIs are `mdp4_dtv_encoder_init()` and `mdp4_dtv_round_pixclk()`.

## Control Flow
Mode set records the adjusted pixel clock, computes horizontal and vertical timing register values, applies sync polarity, clears active-window overrides, and programs DTV timing/underflow registers. Enable programs the CRTC DMA output format, routes to `INTF_LCDC_DTV` on mixer 1, sets and enables the TV and HDMI clocks, then enables DTV output. Disable clears DTV enable, waits for external vsync so the disable latches, disables clocks, and marks the encoder disabled.

## Dependencies
It depends on `mdp4_kms.h`, DRM encoder helpers, common clock APIs through included headers, and MDP4 DTV register macros.

## Integration Points
`mdp4_kms.c` initializes this encoder for `DRM_MODE_ENCODER_TMDS`, sets `possible_crtcs` to the external DMA path, and passes it to HDMI modeset initialization when HDMI exists. The KMS pixel-clock rounding path delegates TMDS rates to `mdp4_dtv_round_pixclk()`.

## Risks
Clock enable errors are logged but do not fully abort or unwind partial enables. Timing uses zero skew and lacks panel/bridge data-enable polarity. Disable uses `WARN_ON(!enabled)`, so repeated disable paths are noisy. The DTV path assumes DMA_E/external-vsync routing.

## Test/Build Signals
Build validates `hdmi_clk` and `tv_clk` names are referenced correctly. Runtime signals include successful clock acquisition, acceptable rounded pixel clocks, no DTV underflow IRQs, and disable waits completing on `MDP4_IRQ_EXTERNAL_VSYNC`.

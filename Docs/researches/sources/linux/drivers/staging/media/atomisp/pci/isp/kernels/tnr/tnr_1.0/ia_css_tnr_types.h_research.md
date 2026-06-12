# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/tnr/tnr_1.0/ia_css_tnr_types.h

## Purpose
Declares the public CSS API configuration for TNR1 temporal noise reduction.

## Important APIs/Data Structures
`struct ia_css_tnr_config` contains `gain`, `threshold_y`, and `threshold_uv`, all in host-facing `ia_css_u0_16` fixed-point form. The comments document that threshold zero disables interpolation and that high frame differences are treated as motion.

## Control Flow
No executable flow. Values are supplied by userspace or CSS defaults, then encoded into `sh_css_isp_tnr_params`.

## Dependencies
Relies on public CSS fixed-point typedefs being visible through the including context.

## Integration Points
Consumed by `ia_css_tnr_encode()` and pipeline parameter APIs for ISP1/ISP2 TNR1.

## Risks
Misinterpreting fixed-point scale changes denoising strength or disables TNR unexpectedly. Threshold semantics interact with motion detection, so aggressive values can cause ghosting while zeros effectively bypass TNR.

## Test/Build Signals
Compile validates typedef visibility. Image-quality tests should cover default, bypass, and high-motion scenes.

# Research: sources/linux/drivers/gpu/drm/sti/sti_tvout.c

## Purpose
`sti_tvout.c` implements the TVOUT glue block and creates DRM encoders for HDMI, HDA, and DVO outputs. It routes main/aux mixer paths into output VIP blocks, programs color conversion matrices and sync selection, controls HD DAC power, and exposes TVOUT debugfs.

## Important APIs/Data Structures
`struct sti_tvout` stores device, DRM device, register base, reset, three encoder pointers, and debugfs state. `struct sti_tvout_encoder` wraps a DRM encoder plus TVOUT pointer. Helpers configure VIP color order, clipping, rounding, input selection, signed input format, and RGB-to-YCbCr matrices.

## Control Flow
Probe maps `tvout-reg`, deasserts reset, and registers as a component. Bind creates HDMI TMDS, HDA DAC, and DVO LVDS encoders with possible CRTCs set to both paths and clone masks covering all three. Encoder enable functions program the preformatter matrix and call output-specific start helpers, which select main/aux VTG sync references and VIP input/format settings. Disable helpers reset the corresponding VIP register and, for HDA, powers down the HD DAC. Unbind cleans up encoders.

## Dependencies
The file depends on Linux component/platform/reset/MMIO APIs, DRM encoder/debugfs helpers, local CRTC path checks, driver declarations, and VTG sync IDs.

## Integration Points
HDMI, HDA, and DVO bridge drivers locate encoders created here by encoder type and attach connectors/bridges. `sti_crtc_is_main()` determines whether the active CRTC is main or auxiliary. TVOUT sits between mixer outputs and physical-output bridge drivers.

## Risks
Encoder creation does not check every allocation before using clone masks, so a failed encoder allocation could lead to null dereferences. The VIP input bypass logic is inverted for STiH407 and hardcoded. Color matrix selection is based only on vertical display height.

## Test/Build Signals
Runtime signals include three encoders present in DRM mode config, bridges attaching by encoder type, debugfs `tvout` showing main/aux routing, VIP registers changing on output enable/disable, and correct HD DAC power state for HDA.

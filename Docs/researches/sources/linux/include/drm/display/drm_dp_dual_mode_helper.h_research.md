# Research: sources/linux/include/drm/display/drm_dp_dual_mode_helper.h

## Purpose
This header defines helpers and register constants for DP++ dual-mode adapters and LSPCON devices. It supports detecting passive/active DVI/HDMI adapters, controlling TMDS output, reading maximum TMDS clock, and switching LSPCON modes.

## Important APIs/data structures
- Register constants define HDMI ID, adaptor ID, OUI, device ID, hardware/firmware revisions, max TMDS clock, I2C speed, TMDS output enable, HDMI pin control/CEC, and LSPCON mode registers.
- `enum drm_lspcon_mode` names invalid, level-shifter, and protocol-converter modes.
- `enum drm_dp_dual_mode_type` classifies none, unknown, type 1 DVI/HDMI, type 2 DVI/HDMI, and LSPCON.
- `drm_dp_dual_mode_read()` and `drm_dp_dual_mode_write()` perform I2C register access.
- `drm_dp_dual_mode_detect()`, `drm_dp_dual_mode_max_tmds_clock()`, `drm_dp_dual_mode_get_tmds_output()`, `drm_dp_dual_mode_set_tmds_output()`, and `drm_dp_get_dual_mode_type_name()` provide adapter management.
- `drm_lspcon_get_mode()` and `drm_lspcon_set_mode()` manage LSPCON mode.

## Control flow
Drivers probe the adapter over the DDC/I2C adapter with `drm_dp_dual_mode_detect()`. If present, they can read limits, enable/disable TMDS output, optionally enable CEC pin behavior through lower-level writes, and switch LSPCON between LS and PCON modes with timeout handling.

## Dependencies
The header includes Linux types and forward declares `struct drm_device` and `struct i2c_adapter`. It depends on I2C access to DP++ adapter registers and DRM logging/context through the device pointer.

## Integration points
GPU/display drivers use this header during connector detection and mode validation for DP++ ports. HDMI output routing, LSPCON HDMI 2.0 conversion, CEC pin control, and maximum TMDS-clock policy depend on these helpers.

## Risks
Type 1 adapters have optional registers, so detection can be ambiguous. LSPCON mode changes are hardware/firmware dependent and timeout-sensitive. Wrong TMDS output control can blank displays. Register fields reused by LSPCON include reserved bits from the dual-mode spec, so code must use helper semantics rather than raw assumptions.

## Test/build signals
Build signals are successful compilation of DP++/LSPCON users. Runtime signals include correct adapter type names in logs, reliable detection over I2C, accurate max TMDS limits, TMDS output toggling, and successful LSPCON mode transitions.

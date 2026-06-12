# Research: sources/linux/drivers/gpu/drm/gma500/oaktrail_lvds.c

## Purpose
Implements Oaktrail LVDS encoder and connector setup, panel power control, panel fitter/scaling programming, fixed-mode discovery, and EDID/GCT/VBT fallback handling.

## Important APIs/Data Structures
Public API is `oaktrail_lvds_init()`. Internal helpers include `oaktrail_lvds_set_power()`, `oaktrail_lvds_dpms()`, `oaktrail_lvds_mode_set()`, `oaktrail_lvds_prepare()`, `oaktrail_lvds_commit()`, `oaktrail_lvds_get_configuration_mode()`, and `oaktrail_lvds_get_max_backlight()`.

## Control Flow
Init allocates GMA encoder/connector wrappers, registers an LVDS connector using shared PSB LVDS connector functions, attaches scaling and backlight properties, discovers EDID through the configured I2C bus or LPC GPIO fallback, then derives a fixed panel mode from EDID, GCT, BIOS VBT, or LVDS VBT. Encoder prepare saves backlight and powers off the panel; mode set enables LVDS port/dither and panel fitter according to scaling property; commit powers the panel back on.

## Dependencies
Depends on DRM EDID/helper APIs, shared LVDS helpers in `psb_intel_lvds.c`, `oaktrail_lvds_i2c_init()`, `gma_power_begin/end()`, Intel BIOS data, and Oaktrail GCT timing data.

## Integration Points
Called by `oaktrail_output_init()` when fuse state selects LVDS. Consumes `dev_priv->gct_data`, `lvds_dither`, `lpc_gpio_base`, and `ops->i2c_bus`.

## Risks
Panel power wait loops have no timeout. Successful LPC fallback stores `connector->ddc` but cleanup ownership is subtle. Missing EDID/GCT/VBT mode causes LVDS init to abandon the panel.

## Test/Build Signals
Signals are LVDS connector registration, preferred fixed mode discovery, scaling property mode changes, and reliable DPMS/backlight cycling.

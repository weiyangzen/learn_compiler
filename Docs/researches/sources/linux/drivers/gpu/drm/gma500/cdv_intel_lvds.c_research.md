# Research: sources/linux/drivers/gpu/drm/gma500/cdv_intel_lvds.c

## Purpose
This file implements Cedarview LVDS panel support, including connector/encoder setup, fixed-panel mode discovery, panel fitter programming, PWM/backlight interaction, and panel power sequencing.

## Important APIs/Data Structures
The public entry point is `cdv_intel_lvds_init()`. `struct cdv_intel_lvds_priv` stores saved LVDS/panel/backlight registers, although save/restore callbacks are empty in this file. Helper callbacks cover DPMS, mode fixup, prepare, mode set, and commit. Connector callbacks cover get modes, mode validation, property changes, and destroy.

## Control Flow
Initialization first checks VBT enablement and LVDS presence, allocates wrappers/private data, creates DDC and encoder/connector objects, attaches scaling/backlight properties, creates a separate I2C bus for backlight control, then discovers the fixed panel mode from DDC preferred mode, VBT LFP mode, or the currently programmed LVDS pipe. Prepare saves PWM duty and powers the panel down; mode fixup replaces requested timings with fixed-panel timings; mode set configures panel fitter and dithering; commit restores a nonzero backlight duty and powers the panel up. Property changes update scaling/backlight/DPMS and may reapply the mode.

## Dependencies
Depends on DMI/I2C headers, DRM CRTC helpers, GMA I2C, VBT fields from `intel_bios`, power wrappers, common backlight code, and Cedarview register definitions.

## Integration Points
Called by `cdv_output_init()`. It consumes VBT state populated by `psb_intel_init_bios()` such as `lvds_enabled_in_vbt`, `child_dev`, `lfp_lvds_vbt_mode`, and dithering flags. It contributes `INTEL_OUTPUT_LVDS` to pipe-type checks used by Cedarview PLL and watermark code.

## Risks
Panel power loops poll without explicit timeout. Save/restore callbacks are empty despite a private save structure. The backlight I2C bus has a FIXME about destroy, though destroy does release `gma_encoder->i2c_bus`. Property handling uses string comparisons and `-1` returns. Fixed-mode discovery depends heavily on firmware correctness.

## Test/Build Signals
Test with panels exposing EDID, panels relying on VBT, and already-lit panels with no EDID. Validate scaling property, backlight property, DPMS on/off sequencing, 18-bit dithering, and pipe selection for PWM. Suspend/resume should preserve usable panel state through common Cedarview save/restore.

# Research: sources/linux/drivers/gpu/drm/gma500/psb_intel_modes.c

## Purpose
Provides a small DDC helper for fetching EDID modes from a connector over an I2C adapter.

## Important APIs/Data Structures
The only public function is `psb_intel_ddc_get_modes(struct drm_connector *connector, struct i2c_adapter *adapter)`.

## Control Flow
The function calls `drm_get_edid()`. If EDID is returned, it updates the connector EDID property, adds EDID modes to the probed mode list, frees the EDID blob, and returns the number of modes added. If EDID is unavailable, it returns 0.

## Dependencies
Depends on Linux I2C, DRM EDID helpers, and `psb_intel_drv.h` for the prototype.

## Integration Points
Used by PSB LVDS mode discovery and can be reused by other display outputs that expose DDC through an `i2c_adapter`.

## Risks
No explicit NULL-adapter guard is present before `drm_get_edid()`. It trusts DRM EDID helpers for validation and does not add fallback modes itself.

## Test/Build Signals
Runtime signal is connector EDID property update and nonzero modes added during LVDS/DDC probing. Build signal is successful linkage with callers in LVDS code.

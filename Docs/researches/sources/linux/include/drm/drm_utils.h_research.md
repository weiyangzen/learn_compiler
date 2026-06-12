# Research: sources/linux/include/drm/drm_utils.h

## Purpose
`drm_utils.h` declares miscellaneous DRM utility functions that may be used outside DRM proper, such as fbdev drivers.

## Important APIs/Data Structures
The header declares `drm_get_panel_orientation_quirk()`, `struct drm_panel_backlight_quirk`, `drm_get_panel_backlight_quirk()`, and `drm_timeout_abs_to_jiffies()`. The backlight quirk stores minimum brightness and a brightness mask.

## Control Flow
Callers can ask for panel orientation quirks based on width and height, query EDID-based backlight quirks, or convert an absolute nanosecond timeout into jiffies for kernel waits.

## Dependencies
The header includes Linux types and forward-declares `struct drm_edid`.

## Integration Points
It connects display quirk handling to panel orientation and backlight behavior and provides timeout conversion usable by DRM and non-DRM display-related code.

## Risks
Quirk matching can misidentify panels if inputs are incomplete or ambiguous. Timeout conversion must handle special absolute timeout values and overflow boundaries correctly in implementation.

## Test/Build Signals
Tests should cover known orientation and backlight quirk matches, unknown panels, EDID-null handling, and timeout conversion for expired, immediate, infinite, and large future values.

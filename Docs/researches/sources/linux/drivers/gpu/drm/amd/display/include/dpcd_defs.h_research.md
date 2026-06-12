# Research: sources/linux/drivers/gpu/drm/amd/display/include/dpcd_defs.h

## Purpose
Defines DisplayPort Configuration Data constants and enums used by AMD display code, especially for panel replay, link tests, PHY test patterns, audio test settings, training patterns, PSR sink state, backlight/source registers, and LTTPR count fallback.

## Important APIs/Data Structures
The header conditionally defines DPCD offsets and bit masks that may not yet exist in `drm_dp_helper.h`. Enums include `dpcd_revision`, downstream port type, link test patterns, color format, bit depth, PHY test patterns, dynamic range, audio test pattern, audio sampling rate, audio channels, audio test pattern periods, training patterns, and PSR sink states.

## Control Flow
No executable control flow. The preprocessor conditionally supplies missing DP definitions, and the enums provide symbolic values for DPCD register programming or interpretation.

## Dependencies
Includes `<drm/display/drm_dp_helper.h>` and uses `#ifndef` guards around fallback definitions to avoid conflicts when upstream DRM headers provide the same symbols.

## Integration Points
DP AUX/link training, panel replay, PSR, backlight, audio test, PHY compliance, and LTTPR handling code can use these constants when reading or writing DPCD registers.

## Risks
Fallback defines must match upstream DRM definitions exactly. As DRM headers gain definitions, duplicate or divergent values can cause compile or behavior problems. Many enum values are direct hardware/DPCD encodings and should not be renumbered.

## Test/Build Signals
Build signals include compatibility with the installed DRM helper header. Runtime signals include correct DPCD reads/writes for panel replay, PSR error/status handling, link/PHY/audio tests, training pattern selection, and LTTPR count access.

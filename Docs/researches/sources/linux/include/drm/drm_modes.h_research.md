# Research: sources/linux/include/drm/drm_modes.h

## Purpose
`drm_modes.h` declares DRM display mode representation and helpers. It models timing parameters, mode status reasons, mode creation/conversion/copy/matching, CRTC timing adjustment, command-line parsing, OF display-mode import, and connector mode-list maintenance.

## Important APIs/Data Structures
- `enum drm_mode_status` enumerates why a mode is accepted or rejected, including timing, clock, memory, panel, stereo, YCbCr 4:2:0, stale, bad, and error states.
- `struct drm_display_mode` stores logical timings, adjusted CRTC timings, physical size, type flags, userspace exposure flag, list node, name, validation status, and HDMI aspect ratio.
- Macros include `DRM_MODE()`, `DRM_MODE_INIT()`, `DRM_SIMPLE_MODE()`, CRTC adjustment flags, match flags, and `DRM_MODE_FMT`/`DRM_MODE_ARG`.
- APIs cover mode allocation/destruction, user-mode conversion, probed add, 4:2:0 checks, preferred mode selection, analog TV/CVT/GTF generation, videomode conversion, OF display-mode parsing, name/vrefresh/timing helpers, copy/init/duplicate/match/equality helpers, validation/pruning/sorting, connector list update, and command-line mode parsing.

## Control Flow
Drivers and helpers create modes from EDID, fixed panels, command line, device tree, CVT/GTF formulas, or analog TV presets. Modes are added to connector probed lists, validated by device/CRTC/encoder/connector constraints, pruned/sorted, and converted to UAPI structs for GETCONNECTOR. Before programming hardware, `drm_mode_set_crtcinfo()` derives adjusted CRTC timings for interlace, doublescan, vscan, stereo, and related flags.

## Dependencies
The header includes Linux HDMI definitions plus `drm_mode_object.h` and `drm_connector.h`. It references videomode, device tree node, display info, connector, command-line mode, and DRM UAPI modeinfo types.

## Integration Points
This header integrates with connector probing, atomic/legacy mode validation, OF panel timing import, HDMI aspect ratio handling, TV mode generation, and KMS user ABI conversion.

## Risks
Logical timings and CRTC-adjusted timings are both present and must not be confused. Userspace can request custom modes that were not in the connector probed list, so source hardware limits belong in CRTC/encoder/bridge validation rather than only connector filtering. Projectors may report zero physical size. OF helpers return `-EINVAL` stubs when `CONFIG_OF` is disabled.

## Test/Build Signals
Build changes under `CONFIG_OF` for device-tree mode helpers. Tests should cover mode creation/destruction, UAPI conversion, vrefresh/name calculation, CRTC timing adjustment flags, equality/match flags, 4:2:0 classification, pruning/sorting invalid modes, CVT/GTF generation, command-line parsing, and OF stub behavior.

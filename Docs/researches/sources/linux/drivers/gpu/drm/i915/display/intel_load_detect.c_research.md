# Research: sources/linux/drivers/gpu/drm/i915/display/intel_load_detect.c

## Purpose
Temporarily assigns a pipe and a simple mode to a connector for load detection, then restores the previous atomic state.

## Important APIs and Data Structures
Exports `intel_load_detect_get_pipe()` and `intel_load_detect_release_pipe()`. Uses a static VESA 640x480@72Hz `drm_display_mode`, `drm_atomic_state`, connector state, CRTC state, and affected plane state.

## Control Flow
`intel_load_detect_get_pipe()` requires the connection mutex, prefers an already assigned CRTC, otherwise locks the first compatible disabled CRTC. It creates both a temporary state and restore-state copy, attaches the connector, activates the CRTC with the load-detect mode, disables planes on that CRTC, commits, waits one vblank, and returns the restore state. `intel_load_detect_release_pipe()` commits the duplicated restore state and drops it.

## Dependencies
Depends on DRM atomic helpers, i915 atomic state, attached encoder lookup, CRTC helpers, modeset locks, and vblank wait.

## Integration Points
Used by connector detection code that needs analog-style load detection using an active pipe. The caller owns modeset acquire context handling and must release the returned restore state.

## Risks
Deadlock retry handling is exposed through `ERR_PTR(-EDEADLK)`, while other failures return `NULL`; callers must distinguish both. Restore-state construction must include connector, CRTC, and affected planes or the temporary mode can leak. Plane disabling removes all planes on the selected CRTC for the detection commit.

## Test and Build Signals
Exercise with busy and idle CRTCs, lock contention returning `-EDEADLK`, commit failures, and restore failures. Build signals include DRM atomic APIs and internal-state flags.

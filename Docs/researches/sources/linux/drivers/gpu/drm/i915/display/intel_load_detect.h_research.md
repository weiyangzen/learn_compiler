# Research: sources/linux/drivers/gpu/drm/i915/display/intel_load_detect.h

## Purpose
Declares load-detect pipe acquisition and release helpers.

## Important APIs and Data Structures
Forward-declares `struct drm_atomic_state`, `struct drm_connector`, and `struct drm_modeset_acquire_ctx`. Exports `intel_load_detect_get_pipe()` and `intel_load_detect_release_pipe()`.

## Control Flow
Callers acquire the appropriate modeset locks, request a temporary pipe state with `intel_load_detect_get_pipe()`, perform detection, then pass the returned state to `intel_load_detect_release_pipe()`.

## Dependencies
Header-level dependency is minimal and relies on DRM atomic/modeset types supplied by users.

## Integration Points
Connector detection paths use this to coordinate temporary modesets without embedding atomic restore logic.

## Risks
The getter can return a valid state, `NULL`, or `ERR_PTR(-EDEADLK)`, so callers need careful error handling.

## Test and Build Signals
Compile connector detection users and test deadlock retry loops around these APIs.

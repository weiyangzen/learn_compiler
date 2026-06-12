# Research: sources/linux/include/drm/drm_self_refresh_helper.h

## Purpose
`drm_self_refresh_helper.h` declares helpers for panels and CRTCs that support self-refresh, allowing atomic state to be altered and timing averages to be updated around self-refresh transitions.

## Important APIs/Data Structures
The header forward-declares `struct drm_atomic_state` and `struct drm_crtc`. APIs are `drm_self_refresh_helper_alter_state()`, `drm_self_refresh_helper_update_avg_times()`, `drm_self_refresh_helper_init()`, and `drm_self_refresh_helper_cleanup()`.

## Control Flow
Drivers initialize self-refresh support for a CRTC, let the helper alter atomic state when entering or leaving self-refresh, update average commit and self-refresh mask timing after commits, and clean up on teardown.

## Dependencies
The header has only forward declarations and relies on DRM atomic and CRTC definitions in the implementation and callers.

## Integration Points
It integrates with atomic commit flows, panel self-refresh behavior, and CRTC power-saving paths.

## Risks
Incorrect timing averages or masks can cause premature self-refresh entry/exit and visible update latency. The helper must be initialized and cleaned up in sync with CRTC lifetime.

## Test/Build Signals
Tests should cover initialization cleanup, atomic state alteration, average timing updates across commit sequences, and behavior when multiple CRTCs participate in a self-refresh mask.

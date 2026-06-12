# Research: sources/linux/include/drm/drm_vblank_helper.h

## Purpose
`drm_vblank_helper.h` declares helper callbacks for integrating vblank handling and vblank timer emulation with CRTC atomic and function tables.

## Important APIs/Data Structures
Atomic helper functions are `drm_crtc_vblank_atomic_flush()`, `drm_crtc_vblank_atomic_enable()`, and `drm_crtc_vblank_atomic_disable()`. `DRM_CRTC_HELPER_VBLANK_FUNCS` initializes CRTC helper callbacks to those functions. Timer helpers are `drm_crtc_vblank_helper_enable_vblank_timer()`, `drm_crtc_vblank_helper_disable_vblank_timer()`, and `drm_crtc_vblank_helper_get_vblank_timestamp_from_timer()`. `DRM_CRTC_VBLANK_TIMER_FUNCS` initializes CRTC funcs for timer-backed vblank.

## Control Flow
Atomic commits call flush/enable/disable helpers at the corresponding commit stages. Timer-backed drivers use enable/disable/timestamp callbacks to emulate vblank events when hardware interrupts are unavailable or unsuitable.

## Dependencies
The header depends on hrtimer types and Linux types, and forward-declares atomic state and CRTC objects.

## Integration Points
It plugs into `struct drm_crtc_helper_funcs` and `struct drm_crtc_funcs`, complementing the core vblank declarations in `drm_vblank.h`.

## Risks
Using timer-backed vblank requires accurate mode timing; bad timing produces wrong event timestamps and pacing. Atomic enable/disable callbacks must match CRTC hardware state to avoid double enabling or missed disables.

## Test/Build Signals
Compile tests should verify macro use in callback initializers. Runtime tests should cover atomic flush event delivery, enable/disable sequencing, timer vblank start/stop, and timestamp generation from timer state.

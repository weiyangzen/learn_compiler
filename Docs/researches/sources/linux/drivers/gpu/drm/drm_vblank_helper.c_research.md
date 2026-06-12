# Research: sources/linux/drivers/gpu/drm/drm_vblank_helper.c

## Purpose
This file provides small helper implementations for DRM drivers that want generic vblank behavior, especially timer-backed vblank handling for hardware without native vblank interrupts.

## Important APIs/Data Structures
Exported APIs are `drm_crtc_vblank_atomic_flush`, `drm_crtc_vblank_atomic_enable`, `drm_crtc_vblank_atomic_disable`, `drm_crtc_vblank_helper_enable_vblank_timer`, `drm_crtc_vblank_helper_disable_vblank_timer`, and `drm_crtc_vblank_helper_get_vblank_timestamp_from_timer`. The important state is the pending `struct drm_pending_vblank_event` in a `struct drm_crtc_state`, the CRTC's event lock, and the timer state owned by the core vblank file.

## Control Flow
`atomic_flush` takes `event_lock`, steals `crtc_state->event`, and either arms it for the next vblank when `drm_crtc_vblank_get` succeeds or sends it immediately when vblank cannot be acquired. `atomic_enable` and `atomic_disable` are direct wrappers around `drm_crtc_vblank_on` and `drm_crtc_vblank_off`. The timer helpers call the core start/cancel functions, and the timestamp helper returns the vblank timeout computed by the core timer state.

## Dependencies
The file depends on DRM atomic state, CRTC objects, managed DRM state, modeset helper vtables, print helpers, and core vblank APIs. It assumes the CRTC function table and helper table have been wired through the vblank helper macros or equivalent driver setup.

## Integration Points
Drivers can install these functions in `struct drm_crtc_helper_funcs` and `struct drm_crtc_funcs`. The helper integrates atomic commit event delivery with the core vblank event list and uses the timer implementation from `drm_vblank.c`.

## Risks
The fallback immediate event path can hide missing vblank support but changes synchronization semantics. Drivers using `atomic_flush` must still ensure their hardware commit ordering is compatible with arming an event for the next vblank. Timer timestamps are synthetic and should not be treated as hardware scanout precision.

## Test/Build Signals
Build signals are exported helper symbols and successful driver linkage through CRTC function tables. Runtime signals include atomic commit events being sent, vblank timer start/cancel calls during enable/disable, and no leaked `crtc_state->event` pointers after flush.

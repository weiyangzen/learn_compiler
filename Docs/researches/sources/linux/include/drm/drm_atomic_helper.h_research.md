# Research: sources/linux/include/drm/drm_atomic_helper.h

## Purpose
This header declares the shared helper layer for DRM atomic modeset checking, committing, plane preparation, legacy IOCTL emulation, suspend/resume duplication, and commit synchronization. It gives drivers a standard implementation path for the common atomic pipeline while still allowing hardware-specific callbacks.

## Important APIs/data structures
- `DRM_PLANE_NO_SCALING` is the fixed-point no-scaling value used by plane-state checks.
- Check helpers include `drm_atomic_helper_check_modeset()`, `drm_atomic_helper_check_plane_state()`, `drm_atomic_helper_check_planes()`, and `drm_atomic_helper_check()`.
- Commit helpers cover disable/enable sequencing, tail functions, async checks, fence/vblank/flip waits, plane prepare/cleanup, state swap, nonblocking setup, and completion signaling.
- Legacy helper entry points include update/disable plane, set config, page flip, page flip target, reset, disable all, and shutdown.
- Suspend/resume helpers duplicate state and recommit duplicated state.
- Inline helpers detect plane enabling/disabling and provide CRTC plane iteration macros.

## Control flow
Typical helper-based drivers validate modeset and plane constraints, prepare plane resources, set up commit tracking, swap state, program disables and enables, wait for fences/vblanks/flip completion as needed, commit planes/writebacks, and clean up old resources. Nonblocking commits use setup/dependency helpers and signal `hw_done` and `cleanup_done` when the driver reaches those stages.

## Dependencies
The header includes `drm_crtc.h`, modeset helper vtables, modeset helper declarations, `drm_atomic_state_helper.h`, and `drm_util.h`. It depends on the atomic state types from `drm_atomic.h`, connector/plane/CRTC state types, framebuffers, pending vblank events, and modeset acquire contexts.

## Integration points
Driver `drm_mode_config_funcs` and helper vtables call these helpers to implement atomic KMS behavior. Bridge integration appears through bridge disable/enable sequencing and bus format propagation. Legacy DRM IOCTL paths can be backed by atomic helpers so legacy callers use the atomic state machinery internally.

## Risks
The helpers impose strict ordering expectations: resources must be prepared before state swap and cleaned only after old buffers are no longer visible. Plane enabling/disabling helpers warn on inconsistent CRTC/framebuffer pairs. Drivers must choose flags such as `DRM_PLANE_COMMIT_ACTIVE_ONLY` carefully because they affect which planes are programmed or disabled after modesets.

## Test/build signals
Build failures generally indicate missing DRM helper or atomic state declarations. Runtime confidence comes from atomic modeset, page flip, async plane update, suspend/resume, writeback, and hotplug tests, plus checking that completion wait paths do not timeout or leak state.

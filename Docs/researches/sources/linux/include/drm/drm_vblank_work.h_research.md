# Research: sources/linux/include/drm/drm_vblank_work.h

## Purpose
`drm_vblank_work.h` declares delayed work items that execute after a target vblank has passed, at realtime priority and outside interrupt context.

## Important APIs/Data Structures
`struct drm_vblank_work` embeds `struct kthread_work`, a pointer to the owning `drm_vblank_crtc`, target vblank count, cancellation depth, and pending-list node. `to_drm_vblank_work()` converts from embedded kthread work. APIs schedule, initialize, cancel synchronously, flush one work item, and flush all work for a CRTC.

## Control Flow
Drivers initialize a work item with a CRTC and kthread callback, schedule it for a target vblank with optional next-on-miss behavior, and then either let it run from the vblank worker or cancel/flush it during teardown or state changes.

## Dependencies
The header depends on Linux kthread work and forward-declared CRTC/vblank types from DRM.

## Integration Points
It uses the `worker`, `pending_work`, and waitqueue fields embedded in `struct drm_vblank_crtc` from `drm_vblank.h`, giving drivers a safe post-vblank execution context.

## Risks
The `count`, `node`, and `cancelling` fields are internal and should not be modified by drivers. Rescheduling during cancellation is explicitly blocked, so drivers must handle cancel/flush ordering carefully. Target sequence misses depend on `nextonmiss` semantics.

## Test/Build Signals
Tests should cover schedule before and after target count, next-on-miss behavior, cancel while pending, cancel while running, flush ordering, and flush-all during CRTC teardown.

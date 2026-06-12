# Research: sources/linux/include/drm/drm_atomic.h

## Purpose
This header defines the core DRM atomic state model used to assemble, validate, commit, and inspect KMS state transitions. It represents old and new state for CRTCs, planes, connectors, color operations, bridge state, and driver private objects, plus the commit synchronization objects needed for nonblocking modesets.

## Important APIs/data structures
- `struct drm_crtc_commit` tracks per-CRTC commit lifetime and completion points: `flip_done`, `hw_done`, and `cleanup_done`.
- `struct drm_atomic_state` is the global transaction container. It owns indexed old/new arrays for colorops, planes, CRTCs, connectors, and private objects, plus flags such as `allow_modeset`, `async_update`, `checked`, and `plane_color_pipeline`.
- `struct drm_private_obj`, `struct drm_private_state`, and `struct drm_private_state_funcs` let drivers include non-KMS shared state in atomic commits.
- `struct drm_bus_cfg` and `struct drm_bridge_state` define atomic bridge bus format and flag state.
- Key functions include state allocation/reference helpers, object state getters, affected-object expansion helpers, private object init/fini, atomic check/commit entry points, and bridge state getters.
- Iterator macros traverse old, new, or old/new state for connectors, CRTCs, colorops, planes, and private objects.

## Control flow
Drivers allocate a `drm_atomic_state`, add objects through `drm_atomic_get_*_state()` or affected-object helpers, validate with `drm_atomic_check_only()` or driver/helper check code, and commit with `drm_atomic_commit()` or `drm_atomic_nonblocking_commit()`. After swap, `state_to_destroy` fields identify which old or new object states must be released. Commit completion progresses through hardware programming, flip/event completion, and cleanup completion.

## Dependencies
The file includes `drm_crtc.h` and `drm_util.h` and relies on kernel primitives such as `kref`, `completion`, `list_head`, `work_struct`, and user pointers. It references many DRM core types declared elsewhere: planes, CRTCs, connectors, encoders, colorops, bridges, mode config, and modeset locks.

## Integration points
Atomic helper code consumes the state and commit structures, especially for setup, state swap, waiting, and cleanup. Connector and bridge headers depend on these types for their atomic state interfaces. Drivers integrate through object duplicate/destroy hooks, private object state hooks, and atomic check/commit callbacks in mode config and helper vtables.

## Risks
Private objects shared by multiple CRTCs can create nonblocking commit ordering hazards and use-after-free risks unless drivers serialize through `drm_crtc_commit`. Inline current-state accessors are explicitly unsafe without the right locking. Misusing `allow_modeset`, direct state mutation after `checked`, or failing to keep `best_encoder`/old-new state coherent can cause incorrect modesets or userspace-visible state drift.

## Test/build signals
This header is compile-checked through DRM/KMS builds. Behavioral signals come from atomic modeset tests, nonblocking commit tests, lockdep coverage for modeset locks, driver suspend/resume paths, and debug output from `drm_state_dump()` and atomic print hooks.

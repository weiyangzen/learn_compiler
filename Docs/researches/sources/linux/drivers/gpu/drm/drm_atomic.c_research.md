# Research: sources/linux/drivers/gpu/drm/drm_atomic.c

## Purpose

This file implements the DRM atomic modeset core. It allocates, duplicates, tracks, validates, commits, clears, and prints atomic state for CRTCs, planes, connectors, color operations, bridge/private objects, and legacy set-config compatibility paths.

## Important APIs/Data Structures

- Atomic state lifecycle APIs include `drm_atomic_state_init()`, `drm_atomic_state_alloc()`, `drm_atomic_state_clear()`, `drm_atomic_state_default_clear()`, and `__drm_atomic_state_free()`.
- Object acquisition APIs include `drm_atomic_get_crtc_state()`, `drm_atomic_get_plane_state()`, `drm_atomic_get_connector_state()`, `drm_atomic_get_colorop_state()`, and `drm_atomic_get_private_obj_state()`.
- Commit APIs include `drm_atomic_check_only()`, `drm_atomic_commit()`, and `drm_atomic_nonblocking_commit()`.
- Private and bridge state support is exposed through `drm_atomic_private_obj_init()`, `drm_atomic_private_obj_fini()`, `drm_atomic_get_bridge_state()`, and old/new private or bridge accessors.
- Helper expansion APIs include `drm_atomic_add_encoder_bridges()`, `drm_atomic_add_affected_connectors()`, `drm_atomic_add_affected_planes()`, and `drm_atomic_add_affected_colorops()`.
- Debugging APIs include `drm_atomic_print_new_state()`, `drm_state_dump()`, and debugfs `"state"` registration under `CONFIG_DEBUG_FS`.
- `struct drm_atomic_state` arrays hold old/new object states plus destroy pointers, commit references, and private-object arrays.

## Control Flow

- Allocation initializes a kref, enables modesets by default, allocates CRTC, plane, and colorop tracking arrays, takes a DRM device reference, and returns either a default or driver-custom state.
- `drm_atomic_get_*_state()` functions lock the relevant modeset mutex using the acquire context, duplicate the current object state through object callbacks, store old/new pointers in the global atomic state, and attach the atomic state backpointer.
- Connector and plane acquisition also pull in associated CRTC state when the object is already routed to a CRTC.
- Clearing destroys duplicated states through object callbacks, drops connector and commit references, clears private objects and fake commits, and resets `state->checked`.
- `drm_atomic_check_only()` runs core plane, CRTC, and connector checks, then the driver `atomic_check`, enforces `allow_modeset`, records when drivers add affected CRTCs, and marks the state checked.
- Blocking and nonblocking commit paths run checking and then call the driver's `atomic_commit()` with the nonblocking flag.
- Legacy `__drm_atomic_helper_set_config()` translates a `struct drm_mode_set` into CRTC, primary-plane, connector, mode, framebuffer, and source/destination atomic state changes.
- State printing walks new atomic state or live device lists and emits plane, colorop, CRTC, connector, HDMI connector, and private object details.

## Dependencies

- Core DRM object headers provide CRTC, plane, connector, framebuffer, bridge, writeback, blend, colorop, and atomic UAPI definitions.
- Modeset locking and wound/wait deadlock handling are required through `state->acquire_ctx` and object mutexes.
- Driver callbacks under `mode_config.funcs`, object `funcs`, and private state `funcs` provide duplication, destruction, validation, commit, and optional printing.
- Debug output depends on DRM debug categories, `drm_printer`, and debugfs when enabled.
- Synchronization with commit completion uses `struct drm_crtc_commit`, krefs, and completions in `drm_crtc_commit_wait()`.

## Integration Points

- DRM atomic IOCTL handling and helper code build `struct drm_atomic_state` instances with these acquisition APIs before checking and committing.
- Display drivers provide object atomic callbacks and global `atomic_check`/`atomic_commit` functions consumed by this core.
- Bridge chains and shared hardware resources integrate through bridge state and `struct drm_private_obj`.
- Legacy KMS paths and DRM clients use the exported helper functions to express set-crtc and plane-disable operations in atomic terms.
- Debugfs consumers inspect `/sys/kernel/debug/dri/*/state` to troubleshoot live atomic object state.

## Risks

- All `drm_atomic_get_*_state()` paths require a valid acquire context and must restart on `-EDEADLK`; callers that treat it as fatal can break normal ww-mutex behavior.
- Once `state->checked` is true, adding more object state is warned against. Callers must assemble all state before checking.
- Core checks are sanity checks only. Hardware-specific constraints such as bandwidth, scaling limits, primary-plane coverage, and format combinations must be enforced by driver `atomic_check`.
- Connector array growth is dynamic because connectors can be hotplugged; changes here must preserve references and zero initialization.
- The clear/free path has many per-object destroy callbacks and references. Missing one can leak state, while clearing the wrong pointer can double-free driver-owned state.
- Direct plane switching between active CRTCs is rejected by core logic, so users or helpers must disable then re-enable in separate state transitions.

## Test/Build Signals

- Build signal: this file is central DRM core and must compile with atomic modeset, writeback, bridge, colorop, and debugfs configuration combinations.
- Core validation signal: invalid plane FB/CRTC pairs, unsupported formats, out-of-frame source rectangles, invalid damage clips, disabled CRTC events, and active-without-enable CRTC states should fail before driver checks.
- Commit signal: successful blocking and nonblocking commits should call the driver `atomic_commit()` with the expected boolean flag after `state->checked` is set.
- Deadlock signal: callers should exercise `-EDEADLK` backoff paths when lock acquisition conflicts occur.
- Debug signal: `drm_atomic_print_new_state()` and debugfs `"state"` should print coherent old/new or live states, including HDMI connector derived fields when present.

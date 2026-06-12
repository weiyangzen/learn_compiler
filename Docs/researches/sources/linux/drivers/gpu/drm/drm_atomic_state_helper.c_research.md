# Research: sources/linux/drivers/gpu/drm/drm_atomic_state_helper.c

## Purpose
`drm_atomic_state_helper.c` provides default reset, duplicate, and destroy helpers for DRM atomic object state. It is aimed at drivers that do not subclass state objects, while also exposing lower-level `__drm_atomic_helper_*` helpers for drivers that do subclass CRTC, plane, connector, private object, or bridge state.

## Important APIs/Data Structures
- CRTC helpers reset `struct drm_crtc_state`, duplicate blob references, clear derived change flags, handle self-refresh defaults, and destroy mode/color blobs plus commit references.
- Plane helpers reset `struct drm_plane_state` defaults such as rotation, alpha, blend mode, color encoding/range, color pipeline, zpos, and cursor hotspots; duplication references framebuffers and clears one-shot fields; destruction drops framebuffer, fence, commit, and damage-clip references.
- Connector helpers reset `struct drm_connector_state`, initialize TV defaults, duplicate connector references and HDR metadata, clear one-shot writeback jobs, and destroy connector, commit, writeback, and HDR resources.
- TV helpers include `drm_atomic_helper_connector_tv_margins_reset()`, `drm_atomic_helper_connector_tv_reset()`, and `drm_atomic_helper_connector_tv_check()`.
- Private-object and bridge helpers initialize, duplicate, reset, and destroy `struct drm_private_state` and `struct drm_bridge_state`.

## Control Flow
Reset helpers allocate or accept a new state object, initialize object back-pointers and default property values, and assign the live object `state` pointer. Duplicate helpers shallow-copy the current state, then increment references for resources that must survive across atomic transactions and clear transient fields such as commits, fences, events, writeback jobs, damage clips, and change flags. Destroy helpers perform the inverse reference release without assuming ownership of subclass memory; the public non-underscored helpers then free the base state allocation.

TV reset reads defaults from connector properties and command-line mode settings, then populates the analog TV fields in connector state. TV check marks the attached CRTC as needing a mode change or connector change when TV mode, margins, or analog tuning values differ. Bridge reset creates bridge private-object state, and bridge duplication copies the private base plus the bridge pointer.

## Dependencies
The file depends on DRM atomic core types, atomic state helper declarations, blend defaults, bridge objects, connector/CRTC/plane structures, vblank reset, framebuffer reference handling, writeback cleanup, property blob lifetime APIs, Linux slab allocation, and `dma_fence` release helpers.

## Integration Points
Drivers wire these functions into `drm_crtc_funcs.reset`, `atomic_duplicate_state`, and `atomic_destroy_state`, equivalent plane and connector callback tables, and bridge `atomic_*` hooks. The defaults established here are consumed by `drm_atomic_uapi.c` property marshalling and by `drm_atomic_helper.c` validation/commit paths. Blend properties created in `drm_blend.c` are initialized here when present on a plane or CRTC.

## Risks
State duplication uses shallow copies followed by targeted reference management, so newly added pointer fields must be audited carefully or they can leak, double-free, or persist stale one-shot data across commits. Destroy helpers must be paired with the matching duplicate/reset behavior for subclassed state. Commit references are delicate because nonblocking commits may leave abort-completion references when userspace receives `-ERESTARTSYS`. Connector duplication only gets a connector reference when the duplicated state has a CRTC, so incorrect CRTC bookkeeping can affect connector lifetime.

## Test/Build Signals
Build coverage should include drivers using default and subclassed state hooks. Runtime signals include mode config reset on driver load, suspend/resume state duplication and restore, plane property defaults after reset, connector TV property changes causing the expected CRTC flags, writeback job cleanup after one-shot use, framebuffer/fence/blob reference leak checks, and bridge atomic reset/duplicate/destroy paths.

# Research: sources/linux/drivers/gpu/drm/xen/xen_drm_front.c

## Purpose
Implements the core Xen para-virtual DRM frontend. It bridges DRM operations to Xen display protocol requests, manages shared display-buffer bookkeeping, registers the DRM device, and drives the Xenbus frontend state machine.

## Important APIs/Data Structures
`struct xen_drm_front_dbuf` tracks a DRM buffer cookie, framebuffer cookie, and `xen_front_pgdir_shbuf`. Public calls include mode set, display-buffer create, framebuffer attach/detach, page flip, frame-done dispatch, and GEM free handling. `xen_drm_driver` exposes GEM, modeset, atomic, PRIME import, and dumb-buffer creation.

## Control Flow
DRM operations prepare `xendispl_req` structures through `be_prepare_req()`, flush the Xen ring, and wait up to `XEN_DRM_FRONT_WAIT_BACK_MS` for backend completion. Probe initializes frontend state and moves Xenbus to `Initialising`. Backend transitions through `InitWait` create/publish event channels, `Connected` initializes DRM/KMS, and closing states unplug/free the DRM device.

## Dependencies
The file depends on DRM core, GEM, atomic helpers, Xenbus, Xen event/ring protocol definitions, and Xen shared-buffer page-directory helpers. Internal dependencies are configuration, event channels, GEM, and KMS modules.

## Integration Points
It is the central integration point for XenStore-discovered configuration, event-channel rings, DRM KMS pipelines, GEM allocation, and backend protocol operations such as `XENDISPL_OP_DBUF_CREATE`, `SET_CONFIG`, and `PG_FLIP`.

## Risks
Backend timeouts or unexpected Xenbus transitions can leave remote resources uncertain. Cookies are pointer casts, so they are only process/kernel-local identifiers. Buffer destruction differs for frontend- versus backend-allocated memory, making cleanup ordering important during unplug.

## Test/Build Signals
Build requires Xen PV frontend and DRM helpers. Runtime signals include Xenbus state changes, DRM registration, backend request status, page-size rejection at module init, and cleanup paths during remove or backend disconnect.

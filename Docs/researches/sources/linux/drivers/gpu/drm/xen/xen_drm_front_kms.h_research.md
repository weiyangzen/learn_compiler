# Research: sources/linux/drivers/gpu/drm/xen/xen_drm_front_kms.h

## Purpose
Declares the KMS lifecycle and frame-done entry points for the Xen DRM frontend.

## Important APIs/Data Structures
The header forward declares `struct xen_drm_front_drm_info` and `struct xen_drm_front_drm_pipeline`. It exposes `xen_drm_front_kms_init()`, `xen_drm_front_kms_fini()`, and `xen_drm_front_kms_on_frame_done()`.

## Control Flow
There is no executable flow. The main frontend calls init/fini during Xenbus connect/disconnect, and event-channel code calls frame-done delivery from interrupt context.

## Dependencies
The header depends on `<linux/types.h>` for `u64`. Full DRM types remain private to the KMS implementation.

## Integration Points
This is the handoff between Xenbus/core event logic and DRM KMS internals. It keeps the event-channel code from knowing how pending vblank events are stored.

## Risks
`xen_drm_front_kms_on_frame_done()` may be invoked in interrupt context, so implementations must avoid sleeping operations. The current source honors that by canceling delayed work without the synchronous variant.

## Test/Build Signals
Compile validation checks prototype consistency. Runtime validation comes from successful KMS init/fini and page-flip completion delivery.

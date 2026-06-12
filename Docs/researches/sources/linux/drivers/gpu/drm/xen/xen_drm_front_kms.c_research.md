# Research: sources/linux/drivers/gpu/drm/xen/xen_drm_front_kms.c

## Purpose
Implements the DRM/KMS layer for the Xen frontend using simple display pipes, virtual connectors, backend framebuffer attachment, and backend-driven page-flip completion.

## Important APIs/Data Structures
The module defines framebuffer funcs, mode config funcs, and `drm_simple_display_pipe_funcs`. Public APIs are `xen_drm_front_kms_init()`, `xen_drm_front_kms_fini()`, and `xen_drm_front_kms_on_frame_done()`.

## Control Flow
Framebuffer creation wraps `drm_gem_fb_create_with_funcs()` and notifies the backend through `FB_ATTACH`; destruction detaches. Pipe enable sends `SET_CONFIG`, disable clears it, and update captures pending vblank events before sending `PG_FLIP`. A delayed worker releases stalled events if the backend never sends frame done.

## Dependencies
The file depends on DRM atomic, framebuffer/GEM helpers, vblank/event locking, simple-KMS helpers, and Xen frontend protocol functions from the core file.

## Integration Points
It consumes connector formats from `xen_drm_front_conn.c`, frontend configuration from `xen_drm_front_info`, and frame-done notifications from event-channel IRQ handling.

## Risks
No real DRM vblank initialization is used; the driver manually suppresses helper fake vblank and sends pending events. Backend page-flip failures mark the connector disconnected and unblock user space, so transient backend errors can affect connector status.

## Test/Build Signals
Build requires DRM atomic and simple-KMS helpers. Runtime signals include successful mode config initialization, framebuffer attach/detach protocol calls, page-flip events, and timeout worker logs.

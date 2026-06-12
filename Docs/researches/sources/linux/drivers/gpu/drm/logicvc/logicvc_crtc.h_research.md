# Research: sources/linux/drivers/gpu/drm/logicvc/logicvc_crtc.h

## Purpose
Declares the LogiCVC CRTC wrapper and the CRTC functions shared with probe and IRQ code.

## Important APIs/Data Structures
Defines `struct logicvc_crtc` containing `struct drm_crtc` and `struct drm_pending_vblank_event *event`. Exposes `logicvc_crtc_init()` and `logicvc_crtc_vblank_handler()`.

## Control Flow
No substantial control flow is present. The header establishes how core driver code reaches CRTC initialization and vblank handling.

## Dependencies
Depends on DRM CRTC and pending event types through forward declarations and includers.

## Integration Points
Included by `logicvc_drm.c`, `logicvc_interface.c`, and CRTC implementation to connect probe, interface attachment, and interrupt paths.

## Risks
The single stored event pointer assumes serialized DRM event handling. Header consumers must only access the CRTC through initialized `logicvc->crtc`.

## Test/Build Signals
Compile-time signal is successful linkage of CRTC entry points. Runtime signal is vblank dispatch through the declared handler.

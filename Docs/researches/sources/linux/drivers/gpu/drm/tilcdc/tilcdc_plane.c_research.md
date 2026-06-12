# Research: sources/linux/drivers/gpu/drm/tilcdc/tilcdc_plane.c

## Purpose
Implements the single primary plane for tilcdc and validates framebuffer updates for the simple LCDC scanout model.

## Important APIs/Data Structures
Public API is `tilcdc_plane_init`. Static plane funcs use DRM atomic helper operations. Helper funcs provide `tilcdc_plane_atomic_check` and `tilcdc_plane_atomic_update`.

## Control Flow
Atomic check allows disabled planes, requires framebuffer presence, forces CRTC x/y to zero, requires plane size to match CRTC mode, requires pitch to match mode width times bytes per pixel, and marks `mode_changed` if pixel format changes. Atomic update calls `tilcdc_crtc_update_fb` and consumes the pending CRTC event on success. Init allocates a primary universal plane using the format list selected at probe.

## Dependencies
Uses DRM atomic, framebuffer, fourcc, and tilcdc private/CRTC APIs.

## Integration Points
Created by `tilcdc_crtc_create`. Its update path is the normal page-flip/scanout update path into `tilcdc_crtc.c`.

## Risks
No scaling, offsets, overlays, or pitch padding are supported. Pixel format changes require a modeset so raster control is reprogrammed. Event ownership must be handed off carefully to the CRTC update path.

## Test/Build Signals
Expected signals are successful primary plane allocation and atomic failures for nonzero position, mismatched size, or invalid pitch.

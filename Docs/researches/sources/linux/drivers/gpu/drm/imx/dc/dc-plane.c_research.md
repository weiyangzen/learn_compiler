# Research: sources/linux/drivers/gpu/drm/imx/dc/dc-plane.c

## Purpose
This file implements the i.MX8 DC DRM primary plane, including atomic validation and programming of fetch units, layer blends, and content external destinations.

## Important APIs/Data Structures
- `struct dc_plane` from `dc-kms.h` wraps `drm_plane` with fetch unit, constant frame, layer blend, and external destination pointers.
- Supported format list currently contains `DRM_FORMAT_XRGB8888`.
- Validation helpers enforce maximum source size, base address alignment, pitch range, and pitch alignment.
- Plane funcs and helper funcs implement DRM atomic plane operations.

## Control Flow
Atomic check allows disable, requires a CRTC for enabled states, delegates scaling/no-scaling validation to DRM helpers, validates source resolution, and checks framebuffer DMA address/pitch. Atomic update programs fetch-unit layerblend, burst length, stride, source dimensions, format, frame dimensions, base address, and source enable; then configures layerblend primary/secondary inputs, blend mode, position, clocking, and points content external destination at the layerblend. Atomic disable disables the fetch-unit source and restores ED source to the constant frame.

## Dependencies
- DRM atomic, plane, framebuffer, GEM DMA address, fourcc, and helper APIs.
- Local driver, fetch-unit, and KMS headers.

## Integration Points
- `dc_crtc_init()` creates the primary plane through `dc_plane_init()`.
- Fetch-unit, layerblend, constant-frame, and external-destination pointers are selected from `dc_drm->pe` by plane index.
- CRTC flush triggers ED shadow load after plane programming.

## Risks
- Only XRGB8888 is accepted, limiting userspace format choices.
- Plane index is used to select hardware resources; unexpected DRM plane indexing would miswire blocks.
- No scaling is allowed, and max width/height are capped at 8192 pixels.
- `dc_plane_atomic_update()` assumes `fb` is non-NULL after check.

## Test/Build Signals
- DRM atomic check returns `-EINVAL` for invalid CRTC, size, address, or pitch.
- Debug logs identify selected fetch unit and layerblend during updates.

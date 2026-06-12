# Research: sources/linux/drivers/gpu/drm/sprd/sprd_dpu.c

## Purpose
Implements the Unisoc Display Processing Unit component: DRM planes, CRTC, layer programming, DPI/eDPI setup, interrupt handling, and component binding.

## Important APIs/data structures
Defines register maps, `layer_fmts`, `sprd_plane`, plane helpers, CRTC helpers, `sprd_dpu_run()`, `sprd_dpu_stop()`, and `sprd_dpu_driver`.

## Control flow
Component bind creates six DRM planes, creates a CRTC, maps registers, requests IRQ, and initializes wait queues. Atomic plane update writes DMA addresses, pitch, crop, size, position, alpha, format, blend, and rotation into layer registers. CRTC mode setting derives videomode and interface type from the attached DSI encoder. Flush triggers register update or eDPI run and sends pending vblank events. ISR wakes update/stop waits and handles vblank.

## Dependencies
Depends on DRM atomic helpers, GEM DMA framebuffer helpers, component framework, OF graph, MMIO, IRQs, wait queues, and `sprd_dsi.h`.

## Integration points
Bound by the master driver in `sprd_drm.c`. DSI encoder mode flags decide DPI versus eDPI behavior; DSI enable/disable calls exported run/stop functions.

## Risks
Format support is table-driven but unsupported formats map to zero and fail atomic check. Waits time out after 500 ms. EDPI lacks shadow registers, so stop/run sequencing is critical.

## Test/build signals
Builds into `sprd-drm.o`; runtime success is component bind, IRQ registration, vblank operation, and absence of update/stop timeout logs.

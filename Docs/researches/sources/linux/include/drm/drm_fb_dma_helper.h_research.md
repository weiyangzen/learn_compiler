# Research: sources/linux/include/drm/drm_fb_dma_helper.h

## Purpose
`drm_fb_dma_helper.h` declares helpers for extracting DMA-backed GEM objects and scanout addresses from DRM framebuffers.

## Important APIs/Data Structures
The APIs are `drm_fb_dma_get_gem_obj()`, `drm_fb_dma_get_gem_addr()`, `drm_fb_dma_sync_non_coherent()`, and `drm_fb_dma_get_scanout_buffer()`. They operate on `drm_framebuffer`, `drm_plane_state`, `drm_plane`, and `drm_scanout_buffer`.

## Control Flow
Plane update code obtains the per-plane DMA GEM object from the framebuffer, derives the DMA address adjusted by framebuffer offsets and plane source state, optionally syncs non-coherent buffers across old/new plane state, and may fill a scanout buffer abstraction.

## Dependencies
It includes `linux/types.h` and forward-declares DRM device, framebuffer, plane, plane state, and scanout buffer types. It relies on `struct drm_gem_dma_object` declared by the DMA GEM helper header.

## Integration Points
This header sits between GEM DMA memory allocation, KMS framebuffer objects, and plane scanout programming. It is useful for simple display controllers that scan directly from contiguous DMA memory.

## Risks
Address calculation must account for format plane, pitch, framebuffer offset, and source rectangle. Non-coherent sync must be called at the right point to avoid stale scanout. Imported buffers with DMA constraints need matching assumptions from the GEM DMA helper.

## Test/Build Signals
Tests should validate DMA address calculation for multi-plane formats, non-zero offsets, source rectangles, and non-coherent memory transitions. Build checks depend on including DMA GEM object definitions where the returned type is used.

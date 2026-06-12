# Research: sources/linux/drivers/gpu/drm/drm_fb_dma_helper.c

## Purpose
This file provides small helper APIs for DRM framebuffers backed by DMA-contiguous GEM objects. It lets plane and CRTC code recover the underlying `drm_gem_dma_object`, compute the DMA address for the visible source rectangle, synchronize non-coherent DMA memory over damage clips, and expose the current scanout buffer to the DRM panic handler.

## Important APIs/Data Structures
- `drm_fb_dma_get_gem_obj()` returns the DMA GEM object for a framebuffer plane via `drm_gem_fb_get_obj()`.
- `drm_fb_dma_get_gem_addr()` computes the bus address for a framebuffer plane, including framebuffer offsets, plane subsampling, block dimensions, source coordinates, and pitch.
- `drm_fb_dma_sync_non_coherent()` syncs dirty regions for DMA objects whose `map_noncoherent` flag is set.
- `drm_fb_dma_get_scanout_buffer()` fills a `struct drm_scanout_buffer` for panic rendering when the current primary plane has a linear, CPU-mapped DMA GEM buffer.
- Key data structures are `struct drm_framebuffer`, `struct drm_plane_state`, `struct drm_gem_dma_object`, `struct drm_atomic_helper_damage_iter`, and `struct drm_scanout_buffer`.

## Control Flow
Address lookup starts from `fb->obj[plane]`, casts it to the DMA GEM type, adds `fb->offsets[plane]`, then adjusts by the current plane state's 16.16 fixed-point `src_x/src_y`. For chroma planes, the helper divides coordinates by `hsub/vsub`, aligns to format block boundaries, and adds pitch and block-size offsets.

Non-coherent synchronization iterates every framebuffer plane, skips coherent mappings, recomputes that plane's DMA address, initializes a damage iterator from old and new plane state, and calls `dma_sync_single_for_device()` for full pitch-wide scanline ranges covered by each damage clip.

Panic scanout first validates that a plane state and framebuffer exist, rejects non-linear modifiers and imported buffers, requires an already-vmapped `vaddr`, and then publishes format, dimensions, pitch, and an `iosys_map` pointing at the DMA GEM CPU mapping.

## Dependencies
This file depends on DRM damage helpers, GEM framebuffer helpers, DMA GEM helpers, format metadata from `drm_fourcc`, DRM panic scanout types, and Linux DMA mapping APIs. It assumes `drm_gem_fb_create()` or equivalent GEM framebuffer construction populated framebuffer objects and format/pitch/offset metadata correctly.

## Integration Points
Display drivers using `DRM_GEM_DMA_HELPER` can call these helpers from plane update paths, CRTC scanout setup, panic helpers, and damage-aware atomic updates. `drm_fb_dma_sync_non_coherent()` integrates with `drm_atomic_helper_damage_iter` and is intended for `.atomic_update` implementations. `drm_fb_dma_get_scanout_buffer()` integrates with panic screen support through `struct drm_plane_helper_funcs.get_scanout_buffer`-style plumbing.

## Risks
The address helper returns `0` on missing GEM object, so callers must not treat address zero as always valid. The non-coherent sync code dereferences DMA objects without a null check after `drm_fb_dma_get_gem_obj()`, so it relies on valid framebuffer plane objects. Damage sync deliberately ignores horizontal clip bounds and syncs full lines, which is conservative but can cost bandwidth. Panic scanout only works if the driver has already kept the primary DMA object mapped; it will not vmap during panic context.

## Test/Build Signals
Build coverage comes from enabling DRM GEM DMA helpers and drivers that use DMA-backed framebuffers. Functional signals include correct scanout address programming for cropped and subsampled formats, no stale pixels on non-coherent platforms with damage clips, and successful DRM panic output only for linear, non-imported, already-vmapped scanout buffers.

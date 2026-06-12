# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_ttm_buffer.c

## Purpose
This file supplies vmwgfx's TTM backend for buffer objects. It defines standard placements, TTM TT creation/population/destruction, DMA mapping modes, GMR/MOB binding, move handling, eviction policy, swap notifications, and a helper to create pinned populated BOs.

## Important APIs/data structures
Global placements `vmw_vram_placement` and `vmw_sys_placement` describe VRAM and system memory choices. `vmw_piter_start()` initializes a page/DMA-address iterator over `struct vmw_sg_table`. `vmw_bo_sg_table()` exposes the vmwgfx scatter-gather table for a TTM BO. `vmw_bo_driver` is the `ttm_device_funcs` table. `vmw_bo_create_and_populate()` creates, populates, maps, and returns a pinned vmwgfx BO.

## Control flow
TT creation allocates `struct vmw_ttm_tt`, chooses SG or normal TT initialization based on external/imported BOs and DMA mode, and records device-private state. Population uses the TTM pool or PRIME SG DMA addresses. `vmw_ttm_map_dma()` builds an SG table and maps it through the DMA API for map-bind/map-populate modes, while coherent allocation mode uses precomputed DMA addresses. Binding maps pages and then binds either a GMR ID or MOB object; unbind reverses those operations and may unmap DMA for bind-mode mapping. Move handling binds TT-backed non-system destinations, notifies resources/queries, performs null moves for compatible TT placements, or falls back to memcpy moves.

## Dependencies
The file depends on vmwgfx BO/GMR/MOB/query helpers, TTM placement/device APIs, DMA mapping and SG table APIs, DRM PRIME helpers, and vmwgfx memory placement constants.

## Integration points
TTM calls `vmw_bo_driver` for every vmwgfx BO lifecycle event. Resource validation depends on GMR/MOB binding to make backup storage visible to the virtual device. Imported PRIME buffers rely on the external SG path.

## Risks
The DMA mapping comments explicitly note DMA API constraints; callers must not assume arbitrary CPU writes are safe while mapped. Error cleanup around SG allocation and DMA mapping must keep `vsgt->sgt`, `mapped`, and `bound` consistent. Move notifications must be paired on failure to avoid stale resource/query state. MOB allocation during bind can fail after DMA mapping.

## Test/build signals
Build signals include TTM, DMA mapping, and vmwgfx MOB/GMR code. Runtime tests should cover BO creation, PRIME import, moves among system/GMR/MOB/VRAM, eviction, swapout, driver unload, and validation of resources backed by both GMR and MOB memory.

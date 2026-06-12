# Research: sources/linux/drivers/gpu/drm/xe/xe_res_cursor.h

## Purpose
Provides inline cursor helpers for walking TTM resources, scatter-gather tables, and DRM pagemap DMA address arrays as contiguous segments.

## Important APIs/Data Structures
- `struct xe_res_cursor` stores current segment start, size, remaining bytes, memory type, SG/DMA state, and VRAM buddy state.
- `xe_res_first()`, `xe_res_first_sg()`, and `xe_res_first_dma()` initialize cursors for different backing stores.
- `xe_res_next()` advances by a byte count.
- `xe_res_dma()` returns the current DMA/GPU address.
- `xe_res_is_vram()` identifies same-device VRAM segments.

## Control Flow
Initialization selects a path based on resource type: VRAM/stolen resources walk buddy blocks; missing or unsupported resources fall back to a linear TT-style range; SG and DMA initializers walk their own arrays. `xe_res_next()` reduces remaining bytes and either advances within the current segment or finds the next buddy/SG/DMA segment, coalescing adjacent DMA array entries when possible.

## Dependencies
Depends on Linux scatterlist, DRM pagemap, TTM resource/placement/range manager APIs, Xe BO/device/SVM headers, and the Xe VRAM manager.

## Integration Points
Used by memory management, migration, binding, or copy paths that need to iterate physical or GPU-visible resource segments uniformly.

## Risks
Most functions are inline and rely on callers passing aligned DMA ranges and valid resource sizes. SG/DMA walkers warn but can still fail badly if lists are shorter than claimed. VRAM walking assumes the resource block list covers the requested range.

## Test/Build Signals
Build coverage occurs wherever the inline helpers are included. Runtime validation should compare cursor iteration against known TTM/SG/DMA layouts, including partial starts and multi-segment ranges.

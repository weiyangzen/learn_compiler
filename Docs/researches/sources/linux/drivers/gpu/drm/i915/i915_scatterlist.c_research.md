# Research: sources/linux/drivers/gpu/drm/i915/i915_scatterlist.c

## Purpose
`i915_scatterlist.c` implements scatter-gather utilities for i915 memory resources. It trims overallocated sg tables and constructs refcounted sg tables from DRM MM nodes or TTM buddy resources so GPU memory ranges can be represented as DMA-addressed segments.

## Important APIs/data structures
Exports include `i915_sg_trim()`, `i915_refct_sgt_init()`, `i915_rsgt_from_mm_node()`, and `i915_rsgt_from_buddy_resource()`. It uses `struct i915_refct_sgt`, `struct sg_table`, `struct scatterlist`, `struct drm_mm_node`, `struct ttm_resource`, `struct i915_ttm_buddy_resource`, and `struct gpu_buddy_block`.

## Control flow
`i915_sg_trim()` rebuilds a table when `nents` is smaller than `orig_nents`, preserving pages and DMA metadata. `i915_rsgt_from_mm_node()` allocates a refcounted sg table sized from a contiguous DRM MM node, splits it into segments respecting `UINT_MAX` and page alignment, marks the end, and trims. `i915_rsgt_from_buddy_resource()` performs the same segment coalescing across a list of buddy blocks, merging adjacent DMA ranges until segment limits are reached.

## Dependencies
It depends on Linux scatterlist, GPU buddy, DRM MM, `i915_ttm_buddy_manager.h`, and `i915_gem.h` for `GEM_BUG_ON()`.

## Integration points
TTM resource mapping, GGTT/PPGTT page-table construction, memory region export, and object backing-store code can consume the generated `i915_refct_sgt`.

## Risks
Segment length, alignment, and entry count overflow are central risks. Incorrect coalescing can produce invalid DMA ranges; failing to trim wastes memory. The buddy path assumes a non-empty block list and a valid total resource size.

## Test/build signals
Compilation validates type dependencies. Runtime signals include allocation failures (`-ENOMEM`, `-E2BIG`), `GEM_BUG_ON()` alignment checks, and the included `selftests/scatterlist.c` when selftests are enabled.

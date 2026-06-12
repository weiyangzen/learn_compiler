# Research: sources/linux/drivers/gpu/drm/i915/i915_scatterlist.h

## Purpose
`i915_scatterlist.h` exposes optimized i915 scatter-gather iteration helpers and the refcounted sg-table abstraction used for GPU memory resources.

## Important APIs/data structures
The key data structures are `struct sgt_iter`, `struct i915_refct_sgt_ops`, and `struct i915_refct_sgt`. Important macros/functions include `__sgt_iter()`, `__sg_next()`, `for_each_sgt_page`, `__for_each_sgt_daddr`, `__for_each_daddr_next`, `i915_sg_dma_sizes()`, `i915_sg_segment_size()`, `i915_refct_sgt_get()`, `i915_refct_sgt_put()`, `__i915_refct_sgt_init()`, and constructors declared from the C file.

## Control flow
The iterator helpers initialize from an sg list and advance page-sized or caller-sized steps until the segment end is reached, then continue to the next sg entry. Refcount helpers increment or release via `kref` and call the configured release operation.

## Dependencies
The header includes Linux PFN, scatterlist, DMA mapping, Xen detection, and `i915_gem.h`. It forward-declares DRM MM and TTM resource types.

## Integration points
Page-table population, DMA address walking, GEM object backing memory, TTM resource mapping, and memory-region code use these helpers to turn sg tables into pages, DMA addresses, and page-size capability masks.

## Risks
Iterator macros assume page-aligned lengths and valid sg metadata. `i915_sg_segment_size()` deliberately constrains Xen PV guests to `PAGE_SIZE` because i915 cannot tolerate DMA bounce buffering in these paths.

## Test/build signals
Build failures reveal missing scatterlist or DMA API support. Runtime validation comes from `GEM_BUG_ON()` checks in DMA size collection and scatterlist selftests when enabled.

# Research: sources/linux/drivers/gpu/drm/i915/gem/i915_gem_pages.c

## Purpose
This file owns the common GEM object page lifecycle after a backend has supplied an `sg_table`: install pages on an object, pin and unpin backing storage, remove pages for shrink/release, map pages into kernel virtual space, expose page and DMA-address iterators, and provide panic-time scanout write support. It is backend-neutral glue used by shmem, stolen, TTM, userptr, physical, and selftest objects.

## Important APIs/Data Structures
Key APIs include `__i915_gem_object_set_pages()`, `____i915_gem_object_get_pages()`, `__i915_gem_object_get_pages()`, `i915_gem_object_pin_pages_unlocked()`, `__i915_gem_object_unset_pages()`, `__i915_gem_object_put_pages()`, `i915_gem_object_pin_map()`, `__i915_gem_object_flush_map()`, `__i915_gem_object_release_map()`, `__i915_gem_object_page_iter_get_sg()`, `__i915_gem_object_get_page()`, and DMA-address helpers. The central data is `drm_i915_gem_object.mm`: `pages`, `pages_pin_count`, `page_sizes`, mapping state, TLB invalidate cookies, shrinker list linkage, and page iterator radix trees.

## Control Flow
Backends call `__i915_gem_object_set_pages()` after allocating and preparing an `sg_table`; it records page-size capabilities, clears cache dirtiness if needed, initializes page iterators, and links shrinkable objects onto shrink/purge lists. Page acquisition flows through `____i915_gem_object_get_pages()` into `obj->ops->get_pages()` and then increments `pages_pin_count`. Releasing pages first refuses pinned objects, drops mmap offsets, unsets common state, invalidates TLBs, and delegates backend-specific cleanup to `obj->ops->put_pages()`.

Kernel mappings are created by `i915_gem_object_pin_map()`, which pins pages, enforces local-memory write-combined mapping rules, waits on moving fences, and maps either struct pages with `vmap()` or I/O PFNs with `vmap_pfn()`. Page lookup uses a sequential scatterlist cursor plus radix-tree caching to amortize repeated lookups.

## Dependencies
The file depends on DRM cache helpers, panic scanout helpers, i915 object APIs, scatterlist iteration, memory-region metadata, mmap helpers, GT TLB invalidation, and display framebuffer tiling hooks. It assumes object locking contracts from `i915_gem_object.h`.

## Integration Points
All GEM memory backends rely on these helpers to publish pages to the object core. Shrinker integration happens when pages become visible or hidden. TTM uses the DMA and I/O page iterators. Display panic paths use the panic setup/finish helpers to draw into mapped or page-backed scanout buffers.

## Risks
Locking is strict: set/get/unset paths assert object locks, while shrinker list manipulation uses `i915->mm.obj_lock`. Mapping type changes can fail with `-EBUSY` if the map is pinned. Incorrect cache-dirty or page-size metadata can cause stale GPU/CPU data or invalid GTT insertions. Page iterator radix trees must be reset when pages change to avoid stale scatterlist pointers.

## Test/Build Signals
Build coverage requires all backends that call these exported helpers. Runtime signals include GEM shrinker activity, mmap/pin-map tests, local-memory WC mapping failures, panic display paths, and assertions such as `GEM_BUG_ON(!i915_gem_object_has_pages(obj))`.

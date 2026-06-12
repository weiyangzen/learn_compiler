# Research: sources/linux/drivers/gpu/drm/i915/gem/i915_gem_object.c

## Purpose

This file implements core GEM object allocation, initialization, cache/PAT coherency state, close/free handling, mmap teardown, page-finalization, page reads, migration helpers, placement queries, vmap/vunmap, module slab setup, and moving-fence handling.

## Important APIs and Data Structures

Important APIs include `i915_gem_object_alloc()`, `i915_gem_object_free()`, `i915_gem_object_init()`, `__i915_gem_object_fini()`, `i915_gem_object_set_cache_coherency()`, `i915_gem_object_set_pat_index()`, `i915_gem_object_can_bypass_llc()`, `__i915_gem_object_pages_fini()`, `__i915_gem_free_object()`, `i915_gem_flush_free_objects()`, `i915_gem_object_read_from_page()`, `i915_gem_object_evictable()`, `i915_gem_object_migratable()`, `i915_gem_object_can_migrate()`, `i915_gem_object_migrate()`, `i915_gem_object_placement_possible()`, and `i915_gem_object_needs_ccs_pages()`.

The dominant data structure is `struct drm_i915_gem_object` and its `ops`, VMA list/tree, LUT list, mmap-offset tree, memory-region state, cache/PAT fields, and reservation object.

## Control Flow

Allocation uses a slab cache and initializes DRM GEM funcs. `i915_gem_object_init()` sets VMA/mmap/LUT/page-iterator containers, object ops, allocation flags, and initial madvise state. Cache coherency helpers translate cache level or PAT index into `pat_index`, `cache_coherent`, and `cache_dirty`.

Close handling revokes mmap access for the closing file and removes context handle-LUT entries associated with the object. Free handling is deferred: `i915_gem_free_object()` queues objects through an RCU-aware free list, `i915_gem_flush_free_objects()` drains it, `__i915_gem_object_pages_fini()` destroys VMAs, releases mmap offsets, resets page pin count, and puts backing pages, then `__i915_gem_free_object()` releases backend resources.

Page reads dispatch to kmap for struct-page backing or IO mapping for iomem backing. Evictability and migratability inspect page pins, VMA pins, memory region, placement count, and backend migration support. Migration checks target region existence, alignment, evictability, backend support, and allowed user placements before calling backend `ops->migrate`.

## Dependencies

The file depends on DRM GEM core, TTM object aliasing, DMA reservation locks, i915 VMA lifetime, mmap release helpers, dmabuf export, clflush and memcpy helpers, PXP metadata, memory-region placement, tracepoints, and selftest inclusion.

## Integration Points

This is the common object substrate used by internal objects, LMEM objects, mmap, execbuffer, frontbuffer, userptr, dmabuf, TTM, and display paths. Its `drm_gem_object_funcs` hooks integrate object close, free, export, vmap, and vunmap with DRM core.

## Risks

Object lifetime is split across file close, DRM refcounting, RCU, workqueue freeing, backend release, and mmap revocation. Missing one reference or lock can leak VMAs, leave stale mmap offsets, or free objects visible to RCU readers. Cache/PAT state is nuanced for user PAT objects and LLC-bypass-capable platforms. Migration decisions are advisory unless the object is locked or pinned as required.

## Test and Build Signals

Build signals include slab object layout, DRM funcs, and backend ops compatibility. Runtime signals include GEM object selftests, coherency selftests, migration tests, huge object/page tests, fd close tests, mmap teardown tests, dmabuf import/export tests, and shrinker/free-list stress.

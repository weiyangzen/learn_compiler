# Research: sources/linux/drivers/gpu/drm/i915/gem/i915_gem_shmem.c

## Purpose
This file implements the system-memory shmem GEM backend. It creates shmem-backed GEM objects, allocates and releases pagecache-backed scatter-gather tables, handles shrink/truncate/writeback behavior, supports optimized pre-page-instantiation pwrite, and sets up the system memory region used by normal i915 GEM objects.

## Important APIs/Data Structures
Key APIs include `shmem_sg_alloc_table()`, `shmem_sg_free_table()`, `__shmem_writeback()`, `__i915_gem_object_release_shmem()`, `i915_gem_object_put_pages_shmem()`, `i915_gem_object_create_shmem()`, `i915_gem_object_create_shmem_from_data()`, `i915_gem_shmem_setup()`, and `i915_gem_object_is_shmem()`. The backend registers `i915_gem_shmem_ops` with get/put/truncate/shrink/pread/pwrite/release hooks.

## Control Flow
Object initialization creates a shmem file, configures GFP masks, initializes GEM object domains to CPU, selects cache coherency based on LLC/platform generation, marks the object as struct-page backed, and links it into the system memory region.

Page allocation builds an `sg_table` by reading folios from the shmem mapping while marking the mapping unevictable. It coalesces physically contiguous folios up to the device segment limit, invokes i915 shrink attempts before falling back to VM reclaim, prepares pages for GTT DMA, retries at page-sized segments if DMA remapping fails, applies bit-17 swizzling if needed, marks cache dirty for LLC bypass cases, and publishes pages. Release reverses GTT preparation, preserves bit-17 state, marks dirty/accessed folios, clears unevictable state, and frees the table.

Shrink behavior truncates DONTNEED objects, treats already-purged objects as complete, and optionally writes back shmem folios. The pwrite path writes directly into the shmem file only before pages are instantiated.

## Dependencies
The file uses Linux shmem, folio batching, writeback, swap/reclaim flags, DRM GEM huge shmem mounts, i915 scatterlist helpers, tiling/swizzle helpers, region creation, cache flushing, and shrinker integration.

## Integration Points
This is the default system-memory backend and feeds common page lifecycle code in `i915_gem_pages.c`. TTM also reuses `shmem_sg_alloc_table()`, `shmem_sg_free_table()`, and `__shmem_writeback()` for shmem TT storage. The physical backend can take over a shmem object and later write data back through shmem release helpers.

## Risks
The allocation loop is sensitive to reclaim recursion and OOM behavior; it deliberately shrinks i915 objects before allowing broader reclaim. Unevictable mapping state must be cleared on all exits. Dirty, cache-coherency, and bit-17 swizzle bookkeeping are required to avoid data corruption. Large-file and huge-page mount handling must preserve expected error codes.

## Test/Build Signals
Build signals include shmem, folio, and DRM GEM huge-mount APIs. Runtime signals include normal GEM object creation, pwrite before first GPU use, shrinker reclaim, truncate on madvise DONTNEED, DMA remap fallback to 4K segments, and platform-specific cache/swizzle tests.

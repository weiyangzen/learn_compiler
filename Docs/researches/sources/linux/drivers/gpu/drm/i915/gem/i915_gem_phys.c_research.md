# Research: sources/linux/drivers/gpu/drm/i915/gem/i915_gem_phys.c

## Purpose
This file converts selected shmem GEM objects into a single physically contiguous coherent DMA allocation and supplies direct CPU pread/pwrite helpers for that physical backing. It is a legacy/special path for callers that need contiguous physical storage rather than normal shmem scatter-gather pages.

## Important APIs/Data Structures
Important functions are `i915_gem_object_attach_phys()`, `i915_gem_object_get_pages_phys()`, `i915_gem_object_put_pages_phys()`, `i915_gem_object_pwrite_phys()`, `i915_gem_object_pread_phys()`, and the internal transfer helper `i915_gem_object_shmem_to_phys()`. The backing is represented as a one-entry `sg_table` whose page pointer is the coherent allocation address and whose DMA address is returned by `dma_alloc_coherent()`.

## Control Flow
`i915_gem_object_attach_phys()` validates alignment, requires a shmem object with struct pages, unbinds active GPU mappings, rejects purgeable or tiling-quirk objects, and refuses objects with mappings or pinned pages. It then unsets the shmem pages, allocates coherent memory sized to a power-of-two object size, copies every shmem page into the contiguous buffer, flushes CPU caches/chipset state, clears `I915_BO_FLAG_STRUCT_PAGE`, installs the physical pages, permanently pins them, releases the old shmem pages, and drops the memory-region association.

On release, `i915_gem_object_put_pages_phys()` writes dirty contents back to the shmem file page by page, marks pages dirty/accessed as appropriate, frees the scatterlist, and releases the coherent allocation. Pread and pwrite wait for GPU completion, perform user copies directly against the coherent buffer, and flush cache/chipset state around CPU writes.

## Dependencies
The file uses shmem pagecache reads, DMA coherent allocation, DRM cache flushing, GT chipset flushes, object frontbuffer invalidation, tiling checks, and shmem release helpers.

## Integration Points
The shmem backend delegates to the physical pread/pwrite and put-pages paths when an object no longer has struct pages. `i915_gem_object_attach_phys()` is the external transition point from shmem to physical backing.

## Risks
The path assumes the object can fit into a single scatterlist entry and rejects bit-17 swizzling because physical page-number-dependent swizzling would corrupt data. Copy-back failures are ignored per page during release, which preserves teardown but may lose dirty data. It permanently pins physical pages, so misuse can reduce reclaimability.

## Test/Build Signals
The file includes `selftests/i915_gem_phys.c` when selftests are enabled. Build signals include coherent DMA APIs and shmem helpers. Runtime signals include `-EBUSY`, `-EFAULT`, `-EINVAL`, and `-ENOMEM` from attach attempts under invalid object states.

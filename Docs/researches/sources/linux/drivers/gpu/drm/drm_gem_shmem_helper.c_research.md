# Research: sources/linux/drivers/gpu/drm/drm_gem_shmem_helper.c

## Purpose

This file implements GEM helpers for shmem-backed, pageable DRM buffer objects. It manages object allocation, page pinning, vmap reference counting, dumb-buffer creation, mmap fault insertion, madvise and purge behavior, sg-table creation, and PRIME import paths for drivers that use anonymous system memory as their backing store.

## Important APIs/Data Structures

- `struct drm_gem_shmem_object` extends GEM with `pages`, `sgt`, `vaddr`, `madv_list`, `madv`, page/vmap refcounts, write-combine state, and dirty/accessed flags.
- `drm_gem_shmem_funcs` provides default object funcs for free, debug info, pin, unpin, sg-table export, vmap, vunmap, mmap, and VM ops.
- Object lifecycle APIs include `drm_gem_shmem_init()`, `drm_gem_shmem_create()`, `drm_gem_shmem_release()`, and `drm_gem_shmem_free()`.
- Page and pin APIs include `drm_gem_shmem_pin_locked()`, `drm_gem_shmem_unpin_locked()`, `drm_gem_shmem_pin()`, `drm_gem_shmem_unpin()`, and `drm_gem_shmem_put_pages_locked()`.
- Mapping APIs include `drm_gem_shmem_vmap_locked()`, `drm_gem_shmem_vunmap_locked()`, `drm_gem_shmem_mmap()`, and `drm_gem_shmem_vm_ops`.
- Memory-pressure APIs include `drm_gem_shmem_madvise_locked()` and `drm_gem_shmem_purge_locked()`.
- PRIME APIs include `drm_gem_shmem_get_sg_table()`, `drm_gem_shmem_get_pages_sgt()`, `drm_gem_shmem_prime_import_sg_table()`, and `drm_gem_shmem_prime_import_no_map()`.

## Control Flow

- Initialization installs default funcs if needed, initializes either a private or shmem-backed GEM object, creates a fake mmap offset, initializes `madv_list`, and adjusts the shmem mapping GFP mask to avoid movable-zone allocation for pinned pages.
- Page acquisition is protected by the GEM reservation lock. `drm_gem_shmem_get_pages_locked()` reuses an existing pages array when possible, otherwise calls the GEM core `drm_gem_get_pages()` and optionally sets pages write-combined on x86.
- Pinning increments `pages_pin_count`, acquiring pages on the transition from zero. Unpinning drops the pin count and releases pages when the count reaches zero.
- vmap on imported objects delegates to `dma_buf_vmap()`. Native objects reuse an existing vmap when possible, otherwise pin pages, vmap the page array, set the vmap use count, and mark pages dirty/accessed for eventual put.
- release handles imported objects through PRIME destruction. Native objects lock the reservation object, warns on live vmaps, unmaps and frees sg-tables, releases pages, checks page refcounts, unlocks, then calls GEM object release.
- madvise only changes `madv` while the object has not already been purged. Purge requires a purgeable object, unmaps DMA sg-tables, releases pages, marks `madv = -1`, unmaps VMAs, frees the mmap offset, truncates shmem, and invalidates mapping pages.
- mmap delegates imported objects to `dma_buf_mmap()` after clearing shmem VM hooks. Native mmap rejects COW mappings, pins pages, sets PFNMAP/DONTEXPAND/DONTDUMP, and configures write-combine page protection when requested.
- VM faults insert PFNs from the pinned page array, optionally using PMD-size mappings when supported and aligned. Write faults mark the underlying folio dirty.
- sg-table creation pins pages, converts them to an sg-table, maps the table for DMA, caches it in `shmem->sgt`, and unwinds pages on failure.

## Dependencies

- GEM core provides object initialization, shmem page extraction, mmap offsets, VMA lifetime helpers, imported-object checks, and handle creation.
- Linux VM and shmem APIs provide page arrays, vmap/vunmap, PFN insertion, huge-fault handling, dirty/accessed tracking, truncation, and mapping invalidation.
- DMA mapping and PRIME APIs provide sg-table conversion, DMA mapping, dma-buf import, attachment, vmap, mmap, and destruction.
- KUnit visibility controls optional unlocked wrapper exports for direct shmem helper testing.

## Integration Points

- Drivers can use `drm_gem_shmem_create()` for custom buffers or `drm_gem_shmem_dumb_create()` as `drm_driver.dumb_create`.
- Object funcs from `drm_gem_shmem_funcs` connect GEM core mmap, vmap, pin, PRIME export, and debug output to shmem behavior.
- PRIME import callbacks can use either sg-table import or no-map import depending on whether the importing driver wants immediate DMA mapping.
- Driver shrinkers and memory-pressure code use madvise/purge helpers to drop reclaimable shmem backing.
- KUnit-only wrapper exports support unit testing of vmap, vunmap, madvise, and purge without going through object funcs.

## Risks

- Page, pin, and vmap refcounts are interdependent. Incorrect pairing can leak pinned pages, unmap live vmaps, or leave write-combine attributes installed.
- Imported and native objects have distinct mapping, release, and mmap paths; mixing assumptions between them can double-free sg-tables or incorrectly access dma-buf memory.
- `drm_gem_shmem_mmap()` requires pages to be pinned before faults. VM open on fork expects an existing pages reference and warns otherwise.
- Purge removes mmap offsets and truncates shmem backing. Drivers must not keep stale CPU or GPU mappings after purge.
- PFN insertion handles huge mappings only for supported PMD cases; other orders fall back, so performance and fault behavior vary by architecture.
- Write-combine page attribute changes are x86-specific in this file, so drivers must not assume identical cache handling on every architecture.

## Test/Build Signals

- Build signal: shmem-based DRM drivers compile with default object funcs and exported create, dumb-create, pin, mmap, vmap, sg-table, and PRIME helpers.
- mmap signal: userspace mappings should fault in pinned PFNs, reject COW mappings, mark written folios dirty, and release page references on VMA close.
- PRIME signal: export should produce DMA-mapped sg-tables; import should distinguish self-import, mapped import, and no-map import paths.
- Reclaim signal: madvise followed by purge should release sg-tables, pages, mmap offsets, and shmem backing without live refcount warnings.
- KUnit signal: when enabled, wrapper exports can exercise vmap/vunmap, madvise, and purge paths directly.

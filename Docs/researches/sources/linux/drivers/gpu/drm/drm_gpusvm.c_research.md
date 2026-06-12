# Research: sources/linux/drivers/gpu/drm/drm_gpusvm.c

## Purpose

This file implements the DRM GPU Shared Virtual Memory layer. It tracks CPU virtual address intervals with MMU interval notifiers, allocates GPU SVM ranges on faults, maps CPU or device-private pages for DMA access, invalidates GPU mappings when the CPU MM changes, supports device-memory migration workflows, and provides helpers for range lifetime, page validity, unmapping, eviction, and mapping queries.

## Important APIs/Data Structures

- `struct drm_gpusvm` stores the DRM device, target `mm_struct`, CPU address bounds, notifier size, range chunk sizes, operation callbacks, notifier interval tree/list, and `notifier_lock`.
- `struct drm_gpusvm_notifier` represents a coarse CPU address interval registered with `mmu_interval_notifier`; it owns an interval tree and list of ranges inside that notifier.
- `struct drm_gpusvm_range` represents a GPU SVM mapping range with interval-tree nodes, a parent notifier, a refcount, and `struct drm_gpusvm_pages`.
- `struct drm_gpusvm_pages` stores DMA address descriptors, a notifier sequence, page state flags, and an optional `struct drm_pagemap` reference for device memory.
- Public lifecycle and lookup APIs include `drm_gpusvm_init()`, `drm_gpusvm_fini()`, `drm_gpusvm_notifier_find()`, `drm_gpusvm_range_find()`, `drm_gpusvm_range_find_or_insert()`, `drm_gpusvm_range_remove()`, `drm_gpusvm_range_get()`, and `drm_gpusvm_range_put()`.
- Page APIs include `drm_gpusvm_get_pages()`, `drm_gpusvm_range_get_pages()`, `drm_gpusvm_unmap_pages()`, `drm_gpusvm_range_unmap_pages()`, and `drm_gpusvm_free_pages()`.
- Migration and query APIs include `drm_gpusvm_scan_mm()`, `drm_gpusvm_range_evict()`, `drm_gpusvm_has_mapping()`, `drm_gpusvm_find_vma_start()`, `drm_gpusvm_range_pages_valid()`, and `drm_gpusvm_range_set_unmapped()`.

## Control Flow

- Initialization validates whether full SVM mode or simple page-mapping mode is requested. Full mode requires an `mm`, invalidate callback, and chunk sizes; simple mode rejects those fields. Full mode grabs an mm reference, initializes interval trees/lists, and creates `notifier_lock`.
- MMU invalidation enters `drm_gpusvm_notifier_invalidate()`. Non-blockable invalidations fail, blockable invalidations take `notifier_lock` for write, set the notifier sequence, call the driver invalidate callback, and release the lock.
- `drm_gpusvm_range_find_or_insert()` is called by driver fault handling under a driver-side SVM lock. It validates the fault address, gets the mm, finds or allocates a notifier, inserts an MMU interval notifier if needed, looks up the VMA, checks write permission for writable mappings, reuses an existing range if present, chooses a chunk size, allocates a range, inserts it into the notifier, and inserts a newly allocated notifier into the global tree/list.
- Chunk-size selection tries configured chunk sizes in order and requires alignment within the VMA, notifier interval, and GPUVA bounds. Larger chunks are skipped if they overlap existing ranges or fail the optional CPU-pages-present check.
- `drm_gpusvm_get_pages()` reads HMM PFNs for a CPU range, allocates the DMA-address array, retries if the MMU notifier sequence changed, and under `notifier_lock` maps each HMM page either through a DRM pagemap device-memory mapping callback or `dma_map_page()` for system memory.
- Page mapping records compressed address descriptors with interconnect type, order, and DMA direction. Mixed device/system memory can be rejected depending on context flags.
- Unmapping walks encoded DMA address descriptors and calls `dma_unmap_page()` for system memory or `dpagemap->ops->device_unmap()` for device memory, then clears mapping flags and drops pagemap references.
- Range removal unmaps and frees pages, removes the range from the notifier tree/list, drops the range refcount, and removes/frees the parent notifier if it becomes empty.
- `drm_gpusvm_scan_mm()` uses HMM to classify a range as unpopulated, system, matching device pagemap, other device pagemap, mixed, or mixed-device memory.
- `drm_gpusvm_range_evict()` faults the range with no device-private owner to trigger migration back from device memory where applicable.
- `drm_gpusvm_range_set_unmapped()` marks a range invalid during UNMAP notification and records whether the unmap only partially covered the range.

## Dependencies

- Linux HMM and MMU interval notifier APIs provide CPU page discovery, invalidation sequencing, device-private page awareness, and migration interaction.
- DMA mapping APIs map system pages for GPU access and unmap them during invalidation or removal.
- DRM pagemap APIs provide device-memory page identification, reference management, and device map/unmap callbacks.
- Linux interval trees, RB trees, lists, rwsems, mm references, VMA lookup, and mmap locks provide range tracking and address-space synchronization.
- Driver callbacks in `struct drm_gpusvm_ops` supply invalidate handling and optional notifier/range allocation and free hooks.

## Integration Points

- GPU page-fault handlers call `drm_gpusvm_range_find_or_insert()`, optionally migrate memory, call `drm_gpusvm_range_get_pages()`, validate pages under `notifier_lock`, and then commit GPU page-table bindings.
- Driver invalidate callbacks must call `drm_gpusvm_range_unmap_pages()` for affected ranges and mark/unqueue ranges with `drm_gpusvm_range_set_unmapped()` on UNMAP events.
- Driver garbage collectors remove unmapped ranges with `drm_gpusvm_range_remove()` and may call `drm_gpusvm_range_evict()` for partial unmaps backed by device memory.
- Drivers using only the core pages API can initialize without an `mm` and use `drm_gpusvm_get_pages()`/`drm_gpusvm_free_pages()` with externally supplied MM/notifier parameters.
- Optional lockdep integration lets drivers annotate a driver-side SVM lock that must protect range find/insert/remove operations.

## Risks

- The global notifier lock protects range DMA mappings, notifier sequence checks, and invalidation. Drivers must perform the final `drm_gpusvm_range_pages_valid()` check under this lock immediately before committing GPU bindings.
- Non-blockable MMU invalidations return false; driver invalidation paths must be designed for the MMU notifier contract.
- Partial unmap does not split ranges. Drivers are expected to invalidate and destroy the whole range and migrate remaining device-memory pages back to RAM if needed.
- HMM PFN state can change between faulting and binding; sequence retry and per-range validity checks are mandatory.
- Mixed system/device or multi-pagemap pages may be rejected with `-EOPNOTSUPP` depending on context flags, forcing caller retry or eviction logic.
- DMA mappings are created under the notifier lock to avoid accessing freed pages; moving that work outside the protected region would break the IOMMU security model.
- Range and notifier insert/remove require a driver-side lock in addition to `notifier_lock`; omitting it can race GPU fault handling against garbage collection.

## Test/Build Signals

- Build signal: DRM drivers using GPU SVM link exported init/fini, range, page, scan, eviction, and invalidation helpers.
- Fault signal: a GPU fault path should allocate or find a notifier/range, get pages, map DMA addresses, validate under `notifier_lock`, and bind without stale sequence warnings.
- Invalidation signal: CPU unmap or permission changes should invoke the driver invalidate callback, unmap DMA pages, mark ranges unmapped, and cause subsequent page acquisition or binding to retry/fail as appropriate.
- Migration signal: device-private pages should map through DRM pagemap callbacks, scan as matching device memory, and evict back through HMM faulting when requested.
- Cleanup signal: `drm_gpusvm_fini()` should remove remaining MMU interval notifiers, remove all ranges, drop the mm reference, and leave the root interval tree empty.

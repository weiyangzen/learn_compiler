# Research: sources/linux/include/drm/drm_gpusvm.h

## Purpose
`drm_gpusvm.h` declares the DRM GPU Shared Virtual Memory helper API. It tracks CPU address ranges that a GPU may fault, migrate, DMA-map, invalidate, or unmap through MMU interval notifiers. The header is intended for drivers that embed `struct drm_gpusvm` beside a `struct drm_gpuvm` and need a common range/notifier model for SVM-backed GPU mappings.

## Important APIs/Data Structures
- `struct drm_gpusvm_ops` is the driver callback table. Allocation/free callbacks for notifiers and ranges are optional, while `invalidate()` is required and is called under the notifier lock to invalidate GPU page tables.
- `struct drm_gpusvm_notifier` wraps `struct mmu_interval_notifier`, an interval-tree node, ordered list entry, and a cached range tree/list.
- `struct drm_gpusvm_range` represents one SVM mapping range with `kref`, interval-tree/list membership, and `struct drm_gpusvm_pages`.
- `struct drm_gpusvm_pages` stores DMA addresses, a single `drm_pagemap`, notifier sequence, and page-state flags such as unmapped, partial unmap, devmem pages, and DMA mapping.
- `struct drm_gpusvm_ctx` carries per-operation policy: device-private owner, chunk thresholds, timeslice, notifier context, read-only/devmem choices, and mixed mapping allowance.
- Key operations include `drm_gpusvm_init()`, `drm_gpusvm_fini()`, `drm_gpusvm_range_find_or_insert()`, `drm_gpusvm_range_get_pages()`, `drm_gpusvm_range_unmap_pages()`, `drm_gpusvm_get_pages()`, `drm_gpusvm_unmap_pages()`, and `drm_gpusvm_scan_mm()`.

## Control Flow
Drivers initialize a `drm_gpusvm` with address-space bounds, notifier size, chunk sizes, and callbacks. Mapping/fault handling locates or inserts a `drm_gpusvm_range`, then resolves pages according to `drm_gpusvm_ctx`. MMU invalidation flows through the interval notifier into the driver `invalidate()` callback while the notifier lock is held. Iteration helpers walk notifiers and ranges using interval-tree lookup for the first overlapping object, then ordered lists for forward traversal; safe variants cache the next entry before deletion.

## Dependencies
The header depends on Linux `kref`, `interval_tree`, `mmu_notifier`, `rw_semaphore`, `rb_root_cached`, and list primitives. It forward-declares DRM device and pagemap types and expects implementation support from DRM pagemap/SVM code outside this header.

## Integration Points
It integrates with `mm_struct` address spaces, MMU interval notifier invalidation, DRM device lifetime, driver VM locks annotated through `drm_gpusvm_driver_set_lock()`, and page migration/device-private memory through `dev_pagemap`/`drm_pagemap`. It is complementary to `drm_gpuvm.h`: `drm_gpusvm` provides CPU/SVM page tracking while `drm_gpuvm` tracks GPU virtual address mappings.

## Risks
Range and notifier traversal relies on correct locking: the header permits range iteration while holding either the driver SVM lock or notifier lock, but modifying the trees while using non-safe iterators can invalidate traversal. Page flags have mixed lockless and notifier-lock semantics, so writers must respect the comments around creation-time and notifier-lock-only fields. The API assumes only one `drm_pagemap` per range for DMA mapping, and mixed mappings across multiple pagemaps are explicitly unsupported. Lockdep annotation must be set only once.

## Test/Build Signals
Compilation depends on MMU notifier, interval tree, and DRM pagemap declarations being available in the kernel build. `CONFIG_LOCKDEP` changes `drm_gpusvm_driver_set_lock()` from a no-op into a lock dependency annotation. Useful tests would cover range insertion/removal overlap behavior, invalidation callbacks under notifier lock, devmem/system/mixed scan results, safe iterator deletion, and page unmap/free paths.

# Research: sources/linux/drivers/gpu/drm/drm_pagemap.c

## Purpose

This file implements the DRM pagemap core used by GPU shared virtual memory paths to populate anonymous `mm_struct` ranges with device-private pages, migrate data between system RAM, local device memory, and peer device memory, and recover device pages back to RAM on CPU faults or eviction. It wraps Linux `dev_pagemap` callbacks with DRM-specific lifetime, interconnect, DMA mapping, and device-memory-allocation handling.

## Important APIs/Data Structures

The central public APIs are `drm_pagemap_init()`, `drm_pagemap_reinit()`, `drm_pagemap_put()`, `drm_pagemap_migrate_to_devmem()`, `drm_pagemap_evict_to_ram()`, `drm_pagemap_pagemap_ops_get()`, `drm_pagemap_devmem_init()`, `drm_pagemap_page_to_dpagemap()`, `drm_pagemap_populate_mm()`, and `drm_pagemap_destroy()`.

Important local structures include `struct drm_pagemap_zdd`, stored through page/folio zone-device data to point back to the DRM pagemap and the owning `struct drm_pagemap_devmem`, `struct migrate_range_loc`, which groups contiguous migration spans by source device and copy operations, and `struct drm_pagemap_dev_hold`, which defers dropping the provider `drm_device` and module reference from a workqueue.

Driver-supplied data and callback contracts are carried through `struct drm_pagemap`, `struct drm_pagemap_ops`, `struct drm_pagemap_devmem`, `struct drm_pagemap_devmem_ops`, `struct drm_pagemap_migrate_details`, and `struct drm_pagemap_addr`. The static `dev_pagemap_ops` exposes `folio_free`, `migrate_to_ram`, and `folio_split` callbacks to the mm subsystem.

## Control Flow

Initialization starts with `drm_pagemap_init()`, which records the `dev_pagemap`, DRM device, and operations, initializes reference and shrinker links, then calls `drm_pagemap_reinit()` to pin the DRM device and owning module through a `drm_pagemap_dev_hold`. `drm_pagemap_put()` drops references and eventually calls `drm_pagemap_release()`, which adds cached pagemaps to the shrinker path through `drm_pagemap_shrinker_add()` and queues deferred device/module release on `drm_pagemap_work`.

Migration to device memory enters `drm_pagemap_migrate_to_devmem()`. It validates that the device-memory ops provide device PFN population and both copy directions, checks that the target virtual range is a single anonymous VMA under the mmap lock, allocates migration scratch arrays, creates a `drm_pagemap_zdd`, and runs `migrate_vma_setup()`. The function rejects partial/raced ranges unless migration details allow same-pagemap fragmentation, populates destination device PFNs, stamps device pages with zone-device data, batches system-to-device and peer-to-local copies with `drm_pagemap_migrate_range()`, finalizes the VMA migration, and consumes the caller's devmem reference through the zdd even on error paths after zdd ownership is established.

DMA setup is split through `drm_pagemap_migrate_map_pages()` and `drm_pagemap_migrate_unmap_pages()`. System RAM pages use `dma_map_page()`/`dma_unmap_page()`, while zone-device pages call the source pagemap's `device_map()` and `device_unmap()` operations. Device-private pages from the same pagemap may be skipped or counted depending on `can_migrate_same_pagemap`; peer-device pages are logged as interconnect migrations.

Migration back to RAM happens in two paths. `drm_pagemap_evict_to_ram()` works without the mmap lock by using `migrate_device_pfns()`, allocating system folios, copying from device memory through `copy_to_ram()`, and retrying a bounded number of times until the devmem allocation detaches. CPU faults call the `dev_pagemap_ops.migrate_to_ram` hook, which routes to `__drm_pagemap_migrate_to_ram()`, clamps the migration range to the VMA, honors `timeslice_expiration`, allocates RAM folios with VMA context, copies from device memory, and finalizes with `migrate_vma_pages()`/`migrate_vma_finalize()`.

Device-page release uses `drm_pagemap_folio_free()` to put the zdd reference. Splitting a device folio uses `drm_pagemap_folio_split()` to copy the pgmap pointer and take a new zdd reference for the new folio.

## Dependencies

The file depends on Linux migration, dev_pagemap, folio, DMA mapping, kref, completion, workqueue, module-reference, mmap, VMA, and zlib-free core memory-management facilities. DRM dependencies include `drm_device` lifetime management, debug logging, pagemap public headers, and the shrinker/cache helpers provided by `drm_pagemap_util.c`.

Driver integration is callback-driven. Pagemap providers must implement `populate_mm()`, optional `destroy()`, device mapping/unmapping through `struct drm_pagemap_ops`, and device-memory allocation operations such as `populate_devmem_pfn()`, `copy_to_devmem()`, `copy_to_ram()`, and optional `devmem_release()`.

## Integration Points

The file is an mm/DRM bridge. GPU SVM implementations call `drm_pagemap_populate_mm()` or their own `populate_mm()` callback to install device pages in an address space, call `drm_pagemap_migrate_to_devmem()` to move anonymous VMA contents to device memory, and call `drm_pagemap_evict_to_ram()` during eviction or device teardown.

The `drm_pagemap_pagemap_ops_get()` result is intended to be installed in a `struct dev_pagemap` so CPU faults on device-private pages can recover data to system RAM. The zdd wrapper connects individual zone-device pages back to DRM devmem allocations, enabling page-free release, page-to-pagemap lookup, and same-allocation migration decisions.

Lifetime integrates with DRM device teardown by holding a `drm_device` and module reference while a pagemap is active or cached. The release path deliberately defers final device/module puts to a workqueue because page-free paths may run from contexts where those puts are unsafe.

## Risks

The lifetime contract is subtle. `drm_pagemap_migrate_to_devmem()` documents that the devmem reference is consumed, but before a zdd is allocated the `err_out` path directly calls `devmem_release()`. Callers must not reuse a devmem allocation after handing it to this API. `drm_pagemap_page_to_dpagemap()` assumes the page really carries DRM pagemap zone-device data and may dereference invalid state otherwise.

Migration is all-or-nothing for many ranges and can return `-EBUSY` on races, partial collection, existing local device pages, or finalization losses. Large folio/compound-page handling is present, but fallback from THP allocation to smaller pages is a TODO in the RAM-population path. The code also assumes operation arrays and scratch buffers remain aligned with folio order skipping.

Panic-free and reclaim-safe behavior depends on `drm_pagemap_destroy(dpagemap, true)` implementations respecting the `is_atomic_or_reclaim` flag. The deferred module/device unhold path relies on `module_exit()` flushing `drm_pagemap_work`; missing flushes would expose module unload races.

Peer-device DMA mapping delegates correctness to each pagemap provider's `device_map()`/`device_unmap()` operations. Incorrect interconnect or order metadata in encoded `drm_pagemap_addr` values can cause bad DMA unmaps or copy ranges.

## Test/Build Signals

Build signals include successful compilation with mm migration APIs, `dev_pagemap_ops` fields, DRM pagemap headers, and exported GPL symbols visible to GPU drivers. Lockdep builds exercise `drm_pagemap_shrinker_might_lock()` through the util companion.

Runtime signals include successful SVM range migration to device memory, CPU faults migrating pages back without `VM_FAULT_SIGBUS`, eviction completing and detaching devmem allocations, clean release of zdd references on page free and folio split, no leaked DRM device/module references after pagemap release, and clear debug logs for own-page, peer-page, and local interconnect migration counts.

# Research: sources/linux/include/drm/drm_gem.h

## Purpose
`drm_gem.h` defines the Graphics Execution Manager core object, object function table, LRU helper, GEM file-operation macros, object lifetime APIs, mmap and handle helpers, reservation locking helpers, and GPUVA list support.

## Important APIs/Data Structures
`enum drm_gem_object_status` reports resident, purgeable, and active state for fdinfo. `struct drm_gem_object_funcs` includes free/open/close/print/export/pin/unpin/get_sg_table/vmap/vunmap/mmap/evict/status/rss/vm_ops callbacks. `struct drm_gem_lru` tracks GEM objects by page count and list. `struct drm_gem_object` stores kref, handle count, device, optional shmem file, VMA node, immutable size, global flink name, dma-buf/import attachment, reservation object, GPUVA list/lock, object funcs, and LRU membership. APIs cover object init/release/free, mmap, references, handle create/delete/lookup, mmap offset allocation, shmem page get/put, lock/unlock, vmap/vunmap, reservation locking, dumb map offset, LRU operations, eviction, memory-stats sharing, import detection, and GPUVA iteration.

## Control Flow
Drivers allocate a GEM subclass, initialize the embedded base object, create per-file handles, and expose mmap offsets when needed. References are acquired with `drm_gem_object_get()` and released with `drm_gem_object_put()`. dma-buf import/export uses object funcs and attachment fields. Reservation locks protect GPU work and CPU access. LRU helpers support shrinker scans and eviction.

## Dependencies
The header includes kref, dma-buf, dma-resv, list, mutex, optional DRM device for huge pages, and `drm_vma_manager.h`. It references file, VM area, pages, scatter-gather tables, printer, ww acquire contexts, and GPUVM structures indirectly.

## Integration Points
It integrates with DRM file handles, PRIME/dma-buf, mmap, fdinfo memory stats, driver GEM helpers (DMA, shmem, TTM, VRAM), GPUVM, dumb buffers, and driver file operations through `DRM_GEM_FOPS` and `DEFINE_DRM_GEM_FOPS()`.

## Risks
Reference count, handle count, dma-buf references, and global flink names have separate lifetimes. Imported objects may use foreign reservation objects and attachments. mmap offsets must be allocated and freed correctly. GPUVA list locking depends on immediate-mode configuration. LRU shrink callbacks must respect reservation locking.

## Test/Build Signals
Tests should cover handle create/delete/lookup, object refcounting, mmap permissions, PRIME import/export, vmap/vunmap, reservation lock contention, dumb map offsets, LRU scan/eviction, memory stats, and GPUVA list locking. Build checks object func signatures and conditional THP/MMU paths.

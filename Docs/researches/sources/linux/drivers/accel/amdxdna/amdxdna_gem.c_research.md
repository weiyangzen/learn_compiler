# Research: sources/linux/drivers/accel/amdxdna/amdxdna_gem.c

## Purpose
- Implements AMD XDNA buffer-object management across shared shmem BOs, imported dma-bufs, device heap BOs, device-only suballocations, explicit cache sync, HMM invalidation, and BO-usage accounting.

## Important APIs/Data Structures
- Creation and import: `amdxdna_gem_create_shmem_object_cb()`, `amdxdna_drm_create_bo_ioctl()`, `amdxdna_gem_prime_import()`, `amdxdna_drm_create_dev_bo()`, `amdxdna_drm_create_dev_heap_bo()`.
- Mapping and lifetime: `amdxdna_gem_vmap()`, `amdxdna_gem_uva()`, `amdxdna_gem_dev_addr()`, `amdxdna_gem_pin()`, `amdxdna_gem_unpin()`, `amdxdna_gem_obj_free()`.
- HMM path: `amdxdna_hmm_register()`, `amdxdna_hmm_invalidate()`, `amdxdna_hmm_unregister()`, `amdxdna_umap_put()`.
- Query and sync IOCTLs: `amdxdna_drm_get_bo_info_ioctl()`, `amdxdna_drm_sync_bo_ioctl()`, `amdxdna_drm_get_bo_usage()`.
- Main object state: `struct amdxdna_gem_obj`, `struct amdxdna_umap`, per-client `dev_heap`, usage counters, and DRM MM nodes.

## Control Flow
- BO creation dispatches by type: share or command BOs use shmem or imported user buffers, device heaps create a special share BO plus a `drm_mm` allocator, and device BOs become private suballocations carved from that heap.
- Object `open` attaches a BO to a client, updates usage accounting, and optionally maps it into a forced-IOVA domain; `close` drops usage once the last open reference disappears.
- User mmap first registers HMM tracking if supported, then inserts either shmem pages or imported dma-buf pages into the VMA; invalidations mark mappings stale and queue delayed notifier teardown.
- Explicit BO sync pins memory, flushes caches via SG, KVA, or page arrays, and optionally triggers hardware-context debug-buffer synchronization for device-to-host reads.

## Dependencies
- Depends on `amdxdna_ubuf.c` for user-memory dma-buf export, `amdxdna_iommu.c` for force-IOVA mapping, and `amdxdna_ctx.c` for debug-buffer synchronization.
- Uses DRM shmem helpers, dma-buf export and import, MMU interval notifiers, DRM MM, and cache-management helpers.

## Integration Points
- Supplies the GEM object model used by the AMD XDNA PCI driver and by command submission code that pins argument BOs.
- HMM invalidation callbacks feed back into the device backend via `xdna->dev_info->ops->hmm_invalidate`.

## Risks
- This file mixes many memory models: shmem, imported dma-buf, long-term pinned userspace, and device-heap suballocations. Reference, pin, or notifier mistakes can leak memory or expose stale device mappings.
- `dev_heap` suballocation ties BO addressing to a client-local heap BO; any mismatch between heap UVA, heap MM bookkeeping, and device offsets would corrupt all device BO accesses.

## Test/Build Signals
- Build signals: successful linkage against DRM GEM shmem, dma-buf, HMM, and IOMMU helpers.
- Runtime signals: valid BO handles and mmap offsets, correct cache-sync behavior for non-coherent NPU access, and accurate per-client BO-usage reporting.

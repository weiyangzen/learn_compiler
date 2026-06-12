# Research: sources/linux/drivers/gpu/drm/panthor/panthor_gem.c

## Purpose
Implements Panthor GEM buffer object allocation, kernel-only BO mapping, labels, PRIME import/export cache maintenance, optional transparent hugepage backing, debugfs reporting, and explicit BO CPU cache synchronization.

## Important APIs and Data Structures
Public functions include `panthor_gem_init()`, `panthor_gem_create_object()`, `panthor_gem_create_with_handle()`, `panthor_kernel_bo_create()`, `panthor_kernel_bo_destroy()`, label setters, `panthor_gem_sync()`, `panthor_gem_prime_import()`, and debugfs BO printing. The file configures `panthor_gem_funcs` for shmem GEM operations and custom DMA-buf ops for PRIME cache synchronization.

## Control Flow
GEM init optionally creates a hugepage mount. User BO creation creates a shmem object, sets flags and write-combine policy, optionally ties the BO to an exclusive VM root GEM/reservation object, forces page allocation/cache flush for WC mappings, creates a DRM handle, and drops the creation reference. Kernel BO creation creates shmem GEM, makes it exclusive to a VM, labels it, allocates a VA, maps it into the VM, and returns a wrapper with VM reference. Destroy unmaps range, frees VA, drops GEM and VM references, and unmaps CPU vmap if present. PRIME CPU access locks the reservation object and syncs exporter/importer sg tables and kernel vmap ranges. BO sync validates range/type/import status and applies DMA cache maintenance over the requested scatterlist slice.

## Dependencies
Depends on DRM shmem GEM, DMA-buf, DMA mapping, DRM managed hugepage mount helpers, Panthor VM/MMU mapping helpers, Panthor firmware VM detection, `panthor_transparent_hugepage`, and debugfs infrastructure when enabled.

## Integration Points
Called by `panthor_drv.c` BO ioctls, firmware section allocation, heap allocation, scheduler/MMU code requiring kernel BOs, and debugfs/fdinfo paths. Exclusive-VM reservation sharing integrates GEM with VM bind and scheduler reservation locking.

## Risks
Cache coherency is nuanced: write-combine mapping is disabled for coherent devices and explicit cache sync is disallowed for imported buffers. Exclusive VM BOs cannot be PRIME exported. Kernel BO mapping size is aligned to GPU VM page size to avoid overlapping firmware fixed VA sections. Label memory may be const-duplicated and must be freed with `kfree_const()`. Incorrect reservation sharing can break scheduler synchronization.

## Test and Build Signals
Build requires DRM shmem, DMA-buf, and Panthor VM symbols. Runtime signals include BO create/mmap/query/label/sync ioctls, firmware and heap kernel BO allocation, PRIME import/export cache correctness, debugfs `gems` output, and optional transparent hugepage log messages.

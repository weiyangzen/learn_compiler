# Research: sources/linux/drivers/gpu/drm/panthor/panthor_gem.h

## Purpose
Defines Panthor GEM object types, kernel BO wrappers, debugfs metadata, inline vmap helpers, and public GEM/BO APIs.

## Important APIs and Data Structures
`struct panthor_gem_object` extends `drm_gem_shmem_object` with exclusive VM root GEM, Panthor BO flags, label state, and optional debugfs metadata. `struct panthor_kernel_bo` wraps a GEM object, owning VM, VA allocation node, and CPU mapping pointer. Debugfs enums describe imported/exported and kernel/FW-mapped state. Inline helpers convert from DRM GEM to Panthor BO, get kernel BO GPU VA/size, and vmap/vunmap kernel BOs.

## Control Flow
There is no standalone executable flow. Consumers create user BOs through `panthor_gem_create_with_handle()`, create internal mapped buffers through `panthor_kernel_bo_create()`, vmap/vunmap them when CPU access is needed, and destroy them with `panthor_kernel_bo_destroy()`.

## Dependencies
Depends on DRM shmem GEM, DRM MM VA nodes, `iosys_map`, Linux rwsem, and Panthor VM forward declarations. Debugfs printing additionally depends on `seq_file` consumers in debugfs-enabled builds.

## Integration Points
Included by driver ioctl, firmware, heap, MMU, and scheduler code. Kernel BOs are the common backing for firmware sections, queue interfaces, suspend buffers, heap contexts, and heap chunks.

## Risks
Exclusive VM root GEM and shared reservation object contracts are central to correctness; consumers must not export or map exclusive BOs outside their VM. Kernel BO vmap helpers cache `kmap`, so callers must pair access with destruction/vunmap and avoid stale mappings after object teardown.

## Test and Build Signals
Build success validates type/prototype consistency. Runtime validation comes from BO ioctl behavior, firmware/heap internal allocations, PRIME paths, and debugfs GEM listing.

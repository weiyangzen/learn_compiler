# Research: sources/linux/drivers/gpu/drm/v3d/v3d_bo.c

## Purpose
Implements V3D GEM buffer-object creation, destruction, mmap offset lookup, GPU address reporting, import, and virtual mapping helpers.

## Important APIs and Data Structures
Key APIs are `v3d_create_object()`, `v3d_free_object()`, `v3d_bo_create()`, `v3d_prime_import_sg_table()`, `v3d_get_bo_vaddr()`, `v3d_put_bo_vaddr()`, and IOCTL handlers for create, mmap, and BO offset. `struct v3d_bo` wraps a shmem GEM object with GPU MMU metadata.

## Control Flow
Object creation allocates a shmem object with V3D object functions. BO create aligns size, finishes creation by allocating GPU virtual address space, pins/pages the object, maps scatterlist pages into the V3D MMU, then returns a handle for IOCTL callers. Free unmaps virtual addresses, removes MMU PTEs, frees GPU VA space, and releases shmem state. Import finishes MMU setup for imported SG tables.

## Dependencies
Depends on DMA-buf, vmalloc, DRM shmem/GEM helpers through `v3d_drv.h`, V3D MMU APIs, and UAPI V3D ioctl definitions.

## Integration Points
`v3d_drv.c` exposes BO IOCTLs. `v3d_mmu.c` inserts/removes page-table entries. Job submission code uses BO GPU offsets and mappings.

## Risks
MMU insertion/removal and shmem pinning must unwind in correct order. Imported buffers may have scatterlist layouts that stress page table setup. Virtual mapping references must balance get/put.

## Test and Build Signals
Signals include BO create/mmap/get-offset IOCTL success, import tests, GPU VA allocation/free balance, and no stale PTEs after object destruction.

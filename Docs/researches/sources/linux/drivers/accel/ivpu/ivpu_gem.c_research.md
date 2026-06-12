# Research: sources/linux/drivers/accel/ivpu/ivpu_gem.c

## Purpose
Implements the IVPU GEM/BO backend: allocation, dma-buf import, VPU address assignment, MMU binding, ioctl handling, wait semantics, and debug reporting for buffer objects.

## Important APIs/Data Structures
- Core bind/unbind path: `ivpu_bo_bind`, `ivpu_bo_alloc_vpu_addr`, `ivpu_bo_unbind_locked`, `ivpu_bo_unbind_all_bos_from_context`.
- GEM hooks: `ivpu_gem_create_object`, `ivpu_gem_prime_import`, `ivpu_gem_bo_open`, `ivpu_gem_bo_free`, and the `ivpu_gem_funcs` table.
- Allocation helpers: `ivpu_bo_alloc`, `ivpu_bo_create`, `ivpu_bo_create_runtime`, `ivpu_bo_create_global`, and `ivpu_bo_free`.
- User ioctls: `ivpu_bo_create_ioctl`, `ivpu_bo_info_ioctl`, and `ivpu_bo_wait_ioctl`.
- Debug helpers: `ivpu_bo_list`, `ivpu_bo_list_print`, and `ivpu_bo_print_info`.

## Control Flow
BO lifecycle is:
1. Create a DRM shmem BO or import a dma-buf.
2. On GEM open, choose a VPU address range based on flags and allocate a node in the file's MMU context.
3. Bind by obtaining an SG table, mapping it into the IOMMU/MMU, and setting `mmu_mapped`.
4. Optionally vmap mappable BOs.
5. Expose handles and metadata through ioctls.
6. Wait on BO completion using reservation objects.
7. Unmap SG state, remove MMU nodes, and free the GEM object during teardown.

## Dependencies
- Uses Linux dma-buf, highmem, xarray, DRM GEM/shmem/cache/debugfs utilities, and IVPU MMU/context helpers.

## Integration Points
- Firmware, IPC, and runtime shared-memory allocations all use these BO helpers.
- Imported dma-bufs and user-created BOs converge on the same `struct ivpu_bo`.
- Debugfs `bo_list` prints state sourced from this file.

## Risks
- MMU mapping state, SG ownership, and GEM lifetimes are tightly coupled; mistakes can leak mappings or free live buffers.
- Imported and native BOs take different attachment/unmap paths, increasing branching complexity.
- `ivpu_gem_bo_open` assigns VPU addresses on file open, so multi-context behavior depends on careful open/close sequencing.

## Test/Build Signals
- Build signal is strong because multiple ioctls and subsystems depend on these symbols.
- Runtime signals include successful BO create/import/bind, correct VPU addressing, valid wait behavior, and clean unbind on context teardown.

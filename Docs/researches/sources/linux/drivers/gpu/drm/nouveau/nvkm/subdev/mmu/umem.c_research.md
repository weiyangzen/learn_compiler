# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/umem.c

## Purpose
Implements the user-visible memory object wrapper for MMU allocations, including handle lookup, CPU/IO mapping, unmapping, destruction, and creation from NVIF arguments.

## Important APIs/Data Structures
Important APIs are `nvkm_umem_new()` and `nvkm_umem_search()`. `struct nvkm_umem` stores the owning MMU, selected type flags, mappability, IO flag, referenced `nvkm_memory`, client list node, and either BAR VMA or host map pointer.

## Control Flow
Creation unpacks requested type/page/size, validates type index, allocates the wrapper, adjusts page size for mappable memory, calls `nvkm_mem_new_type()`, links the object into the client UMEM list, and returns actual page/address/size. Mapping chooses host `vmap()` for host memory with no args, or backend BAR mapping for VRAM/kind memory. Unmap releases BAR1 VMA or `vunmap()`s host mappings.

## Dependencies
Depends on `umem.h`, `ummu.h`, `core/client.h`, `core/memory.h`, `subdev/bar.h`, NVIF memory headers, and unpack helpers.

## Integration Points
Integrated with `ummu.c` as the memory child class and with `uvmm.c` through `nvkm_umem_search()` when mapping a memory handle into a VMM.

## Risks
Map/unmap state is single-map only and returns `-EEXIST` for duplicate map/unmap states. Cross-client master-list search must hold the correct lock. Error paths after object construction rely on object cleanup by caller.

## Test/Build Signals
Build signal is `nvkm_ummu_sclass()` referencing `nvkm_umem_new()`. Runtime signals include successful UMEM handle lookup, host VA mapping, BAR1 IO mapping, and correct list removal on destruction.

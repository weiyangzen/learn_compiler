# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/mem.c

## Purpose
Implements generic host/system memory objects for the MMU subsystem and dispatches typed memory allocation between VRAM backend callbacks and host allocation.

## Important APIs/Data Structures
Important structure is `struct nvkm_mem`, embedding `struct nvkm_memory` and tracking target, MMU, page count, page array, and either DMA address array or scatterlist. APIs include `nvkm_mem_new_type()` and `nvkm_mem_map_host()`.

## Control Flow
Host allocation validates page size, unpacks optional external DMA/SGL handles, or allocates zeroed pages and DMA maps them. Mapping into a VMM builds `nvkm_vmm_map` with DMA or SGL backing and calls `nvkm_vmm_map()`. Destructor unmaps DMA pages and frees pages/arrays. `nvkm_mem_new_type()` dispatches to backend VRAM allocation when the selected type is VRAM, otherwise to host allocation.

## Dependencies
Depends on `mem.h`, `core/memory.h`, `nvif/if000a.h`, and `nvif/unpack.h`. It uses DMA mapping APIs, page allocation, `vmap()`, and `nvkm_vmm_map()`.

## Integration Points
Integrated with `umem.c` for userspace memory creation and with VMM mapping through `nvkm_memory_func.map`. Backends call this via `nvkm_mem_new_type()` based on MMU type tables.

## Risks
Partial allocation failures rely on object destruction for cleanup; if constructors return after setting `*pmemory`, callers must unref on error. External DMA/SGL arguments bypass local allocation and must be trusted/validated by the caller path. Only system `PAGE_SHIFT` is supported.

## Test/Build Signals
Build signal is linkage to user memory code and VMM core. Runtime signals include successful DMA mapping, host `vmap()` for mappable system memory, and clean destructor unmapping.

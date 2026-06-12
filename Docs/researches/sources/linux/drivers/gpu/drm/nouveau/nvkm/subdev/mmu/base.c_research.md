# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/base.c

## Purpose
Implements the common MMU subdevice: page-table allocation caches, available memory heap/type discovery, global VMM creation, lifecycle construction/destruction, and user object registration.

## Important APIs/Data Structures
Important data structures are internal `struct nvkm_mmu_ptc` page-table cache entries and `struct nvkm_mmu_ptp` suballocation parents, plus public `struct nvkm_mmu_pt`. Main APIs include `nvkm_mmu_ptc_get()`, `nvkm_mmu_ptc_put()`, `nvkm_mmu_ptc_dump()`, `nvkm_mmu_ctor()`, and `nvkm_mmu_new_()`.

## Control Flow
Page-table allocation first handles sub-page-table requests through PTP suballocation, then reuses cached PT objects by size, otherwise allocates instance memory. Oneinit builds `mmu->heap[]` and `mmu->type[]` from VRAM and host capabilities, then creates a global GART VMM if the backend requests one. Dtor releases the global VMM, page-table caches, mutexes, and backend private state.

## Dependencies
Depends on `ummu.h`, `vmm.h`, `subdev/bar.h`, `subdev/fb.h`, and NVIF class headers. It calls memory, RAM, BAR, FB, VMM, and subdev helpers.

## Integration Points
Generation MMU files enter through `nvkm_mmu_new_()`. VMM code obtains hardware page tables through `nvkm_mmu_ptc_get/put()`. User API is exposed by assigning `mmu->user.ctor = nvkm_ummu_new`.

## Risks
The PT cache uses a heuristic of up to eight cached entries per size and must be flushed correctly during destruction/bootstrap. Memory-type ordering affects allocation preference. Host coherent/kind decisions depend on BAR and CPU coherency flags.

## Test/Build Signals
Build signal is linkage from all generation constructors and VMM core. Runtime signals include correct `heap_nr/type_nr` reported to userspace, stable PT cache reuse, and successful global VMM creation when requested.

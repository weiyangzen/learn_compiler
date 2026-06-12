# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/priv.h

## Purpose
Defines the private MMU backend contract, R535 constructor hook, common constructors, kind-table declarations, and hardware page-table allocation structure.

## Important APIs/Data Structures
Important structures are `struct nvkm_mmu_func` and `struct nvkm_mmu_pt`. `nvkm_mmu_func` nests user class descriptors and callbacks for memory allocation/mapping, VMM construction, kind lookup, initialization, destruction, and VMM promotion.

## Control Flow
Generation files define `nvkm_mmu_func` tables and pass them to `nvkm_mmu_new_()` or `r535_mmu_new()`. VMM core obtains and returns page tables through `nvkm_mmu_ptc_get()` and `nvkm_mmu_ptc_put()` declared here.

## Dependencies
Depends on public `subdev/mmu.h` and cross-file declarations for NV04/NV50/GF100/GM200/TU102 kind functions.

## Integration Points
This header is the integration contract among MMU generation files, memory helpers, VMM core, and R535-backed implementations.

## Risks
Callback tables are sparse for some platform GPUs; callers must check support before invoking optional functions. Page-table structure fields are shared with caching/suballocation code, so layout changes affect VMM internals.

## Test/Build Signals
Build signal is compile-time type checking across all MMU source files. Runtime signal is stable callback dispatch and page-table allocation through the common cache.

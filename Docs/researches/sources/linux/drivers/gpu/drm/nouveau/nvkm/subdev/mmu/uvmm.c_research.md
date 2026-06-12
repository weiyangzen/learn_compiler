# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/uvmm.c

## Purpose
Implements user-visible VMM objects and methods for page-size queries, address allocation/free, memory mapping/unmapping, PFN map/clear, and raw managed-range operations.

## Important APIs/Data Structures
Important APIs are `nvkm_uvmm_new()` and `nvkm_uvmm_search()`. Method handlers include `page`, `get`, `put`, `map`, `unmap`, `pfnmap`, `pfnclr`, and raw `get/put/map/unmap/sparse`. `struct nvkm_uvmm` owns a referenced `struct nvkm_vmm`.

## Control Flow
Creation either constructs a new backend VMM or references the global MMU VMM, marks raw mode when requested, optionally promotes it, and reports address-space bounds/page count. Normal methods lock `vmm->mutex.vmm` around VMA tree operations, split VMAs as needed, and call `nvkm_memory_map()` or VMM raw/PFN helpers. Raw methods operate only inside managed ranges and use caller-supplied page shifts and memory handles.

## Dependencies
Depends on `uvmm.h`, `umem.h`, `ummu.h`, `core/client.h`, `core/memory.h`, `nvif/if000c.h`, and unpack helpers.

## Integration Points
Integrates user memory objects with VMM mapping through `nvkm_umem_search()` and connects backend-specific VMM method ranges through `vmm->func->mthd`.

## Risks
Managed/raw checks are critical: normal map/unmap/PFN operations reject raw managed ranges, while raw methods require them. VMA busy flags prevent concurrent map/put/unmap conflicts. The source snapshot contains a duplicate `u64 addr;` declaration in `nvkm_uvmm_mthd_put()`, which is a build-risk signal if not removed elsewhere.

## Test/Build Signals
Build signals include successful compilation of all NVIF method handlers and backend method dispatch. Runtime signals include correct VMA allocation/splitting, memory-handle lookup, raw range enforcement, and clean VMM unref on destruction.

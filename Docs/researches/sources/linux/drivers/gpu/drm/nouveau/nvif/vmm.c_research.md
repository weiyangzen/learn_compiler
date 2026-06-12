# Research: sources/linux/drivers/gpu/drm/nouveau/nvif/vmm.c

## Purpose
Implements client-side NVIF VMM object creation and managed/raw virtual-memory operations.

## Important APIs/data structures
Exports `nvif_vmm_ctor()`, `nvif_vmm_dtor()`, `nvif_vmm_get()`, `nvif_vmm_put()`, `nvif_vmm_map()`, `nvif_vmm_unmap()`, and raw get/put/map/unmap/sparse helpers. Uses `struct nvif_vmm`, `struct nvif_vma`, page capability array, and `NVIF_VMM_V0_*` method payloads.

## Control flow
Constructor creates a VMM object with unmanaged/managed/raw type, then queries each supported page descriptor. Managed helpers request and release VAs, map memory objects, and unmap by address. Raw helpers send explicit address/size/page-shift operations for users like UVMM.

## Dependencies
Depends on NVIF object methods, MMU object, memory objects, VMM interface `if000c`, and versioned VMM map/raw payloads.

## Integration points
Used by both legacy `nouveau_vmm.c` and VM_BIND `nouveau_uvmm.c`; also by memory mapping helpers.

## Risks
Constructor must free partially allocated page arrays on failure. Raw operations bypass local VA tracking, so callers must enforce alignment, lifetime, and sparse-region invariants.

## Test/build signals
Tests should cover managed PTES/LAZY allocation, raw UVMM map/unmap/sparse, page capability enumeration, and destructor cleanup after constructor failure.

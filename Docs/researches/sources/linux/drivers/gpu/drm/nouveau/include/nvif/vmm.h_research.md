# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvif/vmm.h

## Purpose
Declares the NVIF VMM wrapper, virtual address allocation state, map/unmap APIs, raw mapping APIs, and managed/unmanaged VMM modes.

## Important APIs/Data Structures
- Structs: `nvif_mem`, `nvif_mmu`, `nvif_vma`, `nvif_vmm`, `nvif_object`.
- Enums: `nvif_vmm_type`, `nvif_vmm_get`.
- Functions/prototypes: `nvif_vmm_dtor`, `nvif_vmm_put`, `nvif_vmm_unmap`, `nvif_vmm_raw_get`, `nvif_vmm_raw_put`, `nvif_vmm_raw_sparse`.

## Control Flow
Callers construct the wrapper object through `nvif_vmm_dtor`, `nvif_vmm_put`, invoke the declared helpers for object-specific operations, and tear it down through the matching destructor where present. The embedded `nvif_object` or parent pointer carries calls into the common NVIF object/ioctl path.

## Dependencies
- Direct includes: `nvif/object.h`.
- Relies on the standard Linux/Nouveau include path to resolve those headers and on fixed-width integer types from the included layers.

## Integration Points
- Integrated with the common `nvif_object` hierarchy and the NVIF driver operations table.
- Public declarations present: structs `nvif_mem`, `nvif_mmu`, `nvif_vma`, `nvif_vmm`, `nvif_object`; functions `nvif_vmm_dtor`, `nvif_vmm_put`, `nvif_vmm_unmap`, `nvif_vmm_raw_get`, `nvif_vmm_raw_put`, `nvif_vmm_raw_sparse`.

## Risks
The wrapper structs embed common NVIF object state and often expose lifecycle pairs. Missing destructor calls, mismatched map/unmap handling, or stale prototype assumptions can leak object handles or leave MMIO mappings active.

## Test/Build Signals
- Build signal: protected by an include guard.
- validated by compiling the implementation files that include this declaration and by runtime paths that exercise the declared contract.

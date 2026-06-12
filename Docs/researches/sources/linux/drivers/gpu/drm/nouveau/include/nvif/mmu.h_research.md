# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvif/mmu.h

## Purpose
Declares the NVIF MMU object wrapper, heap/type/kind arrays, and memory capability flag constants.

## Important APIs/Data Structures
- Structs: `nvif_mmu`, `nvif_object`.
- Functions/prototypes: `nvif_mmu_dtor`.
- Macro/register families: `NVIF_MEM_VRAM`, `NVIF_MEM_HOST`, `NVIF_MEM_COMP`, `NVIF_MEM_DISP`, `NVIF_MEM_KIND`, `NVIF_MEM_MAPPABLE`, `NVIF_MEM_COHERENT`, `NVIF_MEM_UNCACHED`.
- Defines 8 non-guard macro entries in this header.

## Control Flow
Callers construct the wrapper object through `nvif_mmu_dtor`, invoke the declared helpers for object-specific operations, and tear it down through the matching destructor where present. The embedded `nvif_object` or parent pointer carries calls into the common NVIF object/ioctl path.

## Dependencies
- Direct includes: `nvif/object.h`.
- Relies on the standard Linux/Nouveau include path to resolve those headers and on fixed-width integer types from the included layers.

## Integration Points
- Integrated with the common `nvif_object` hierarchy and the NVIF driver operations table.
- Public declarations present: structs `nvif_mmu`, `nvif_object`; functions `nvif_mmu_dtor`.

## Risks
The wrapper structs embed common NVIF object state and often expose lifecycle pairs. Missing destructor calls, mismatched map/unmap handling, or stale prototype assumptions can leak object handles or leave MMIO mappings active.

## Test/Build Signals
- Build signal: protected by an include guard.
- validated by compiling the implementation files that include this declaration and by runtime paths that exercise the declared contract.

# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvif/object.h

## Purpose
Declares the base NVIF object model, class descriptors, object lifecycle/ioctl/map helpers, and MMIO read/write convenience macros.

## Important APIs/Data Structures
- Structs: `nvif_sclass`, `nvif_object`, `nvif_parent`, `nvif_client`, `nvif_map`, `nvif_mclass`.
- Functions/prototypes: `nvif_object_dtor`, `nvif_object_ioctl`, `nvif_object_sclass_get`, `nvif_object_sclass_put`, `nvif_object_mthd`, `nvif_object_unmap_handle`, `nvif_object_map`, `nvif_object_unmap`.
- Macro/register families: `nvif_handle`, `nvif_object`, `nvif_rd`, `nvif_wr`, `nvif_rd08`, `nvif_rd16`, `nvif_rd32`, `nvif_wr08`, `nvif_wr16`, `nvif_wr32`, `nvif_mask`, `nvif_mthd`.
- Defines 26 non-guard macro entries in this header.

## Control Flow
Callers construct the wrapper object through `nvif_object_dtor`, `nvif_object_ioctl`, invoke the declared helpers for object-specific operations, and tear it down through the matching destructor where present. The embedded `nvif_object` or parent pointer carries calls into the common NVIF object/ioctl path.

## Dependencies
- Direct includes: `nvif/os.h`.
- Relies on the standard Linux/Nouveau include path to resolve those headers and on fixed-width integer types from the included layers.

## Integration Points
- Integrated with the common `nvif_object` hierarchy and the NVIF driver operations table.
- Public declarations present: structs `nvif_sclass`, `nvif_object`, `nvif_parent`, `nvif_client`, `nvif_map`, `nvif_mclass`; functions `nvif_object_dtor`, `nvif_object_ioctl`, `nvif_object_sclass_get`, `nvif_object_sclass_put`, `nvif_object_mthd`, `nvif_object_unmap_handle`, `nvif_object_map`, `nvif_object_unmap`.

## Risks
The wrapper structs embed common NVIF object state and often expose lifecycle pairs. Missing destructor calls, mismatched map/unmap handling, or stale prototype assumptions can leak object handles or leave MMIO mappings active.

## Test/Build Signals
- Build signal: protected by an include guard.
- validated by compiling the implementation files that include this declaration and by runtime paths that exercise the declared contract.

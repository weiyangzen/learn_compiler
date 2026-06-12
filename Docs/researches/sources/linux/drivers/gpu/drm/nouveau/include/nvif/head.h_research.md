# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvif/head.h

## Purpose
Declares the NVIF display-head wrapper and vblank event helper.

## Important APIs/Data Structures
- Structs: `nvif_disp`, `nvif_head`, `nvif_object`, `nvif_event`.
- Functions/prototypes: `nvif_head_ctor`, `nvif_head_dtor`.

## Control Flow
Callers construct the wrapper object through `nvif_head_ctor`, invoke the declared helpers for object-specific operations, and tear it down through the matching destructor where present. The embedded `nvif_object` or parent pointer carries calls into the common NVIF object/ioctl path.

## Dependencies
- Direct includes: `nvif/object.h`, `nvif/event.h`.
- Relies on the standard Linux/Nouveau include path to resolve those headers and on fixed-width integer types from the included layers.

## Integration Points
- Integrated with the common `nvif_object` hierarchy and the NVIF driver operations table.
- Public declarations present: structs `nvif_disp`, `nvif_head`, `nvif_object`, `nvif_event`; functions `nvif_head_ctor`, `nvif_head_dtor`.

## Risks
The wrapper structs embed common NVIF object state and often expose lifecycle pairs. Missing destructor calls, mismatched map/unmap handling, or stale prototype assumptions can leak object handles or leave MMIO mappings active.

## Test/Build Signals
- Build signal: protected by an include guard.
- validated by compiling the implementation files that include this declaration and by runtime paths that exercise the declared contract.

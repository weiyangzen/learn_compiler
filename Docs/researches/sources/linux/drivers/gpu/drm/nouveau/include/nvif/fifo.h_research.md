# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvif/fifo.h

## Purpose
Declares FIFO runlist querying for an NVIF device.

## Important APIs/Data Structures
- Structs: `nvif_device`.
- Functions/prototypes: `nvif_fifo_runlist`.

## Control Flow
Callers construct the wrapper object through `nvif_fifo_runlist`, invoke the declared helpers for object-specific operations, and tear it down through the matching destructor where present. The embedded `nvif_object` or parent pointer carries calls into the common NVIF object/ioctl path.

## Dependencies
- Direct includes: `nvif/device.h`.
- Relies on the standard Linux/Nouveau include path to resolve those headers and on fixed-width integer types from the included layers.

## Integration Points
- Integrated with the common `nvif_object` hierarchy and the NVIF driver operations table.
- Public declarations present: structs `nvif_device`; functions `nvif_fifo_runlist`.

## Risks
The wrapper structs embed common NVIF object state and often expose lifecycle pairs. Missing destructor calls, mismatched map/unmap handling, or stale prototype assumptions can leak object handles or leave MMIO mappings active.

## Test/Build Signals
- Build signal: protected by an include guard.
- validated by compiling the implementation files that include this declaration and by runtime paths that exercise the declared contract.

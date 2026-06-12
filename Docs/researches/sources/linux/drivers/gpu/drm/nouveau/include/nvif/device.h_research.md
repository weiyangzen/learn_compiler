# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvif/device.h

## Purpose
Declares the NVIF device wrapper, discovered device information, runlist metadata, user mapping state, and device lifecycle/time helpers.

## Important APIs/Data Structures
- Structs: `nvif_device`, `nvif_object`, `nv_device_info_v0`, `nvif_fifo_runlist`, `nvif_user`, `nvif_client`.
- Functions/prototypes: `nvif_device_ctor`, `nvif_device_dtor`, `nvif_device_map`, `nvif_device_time`.

## Control Flow
Callers construct the wrapper object through `nvif_device_ctor`, invoke the declared helpers for object-specific operations, and tear it down through the matching destructor where present. The embedded `nvif_object` or parent pointer carries calls into the common NVIF object/ioctl path.

## Dependencies
- Direct includes: `nvif/object.h`, `nvif/cl0080.h`, `nvif/user.h`.
- Relies on the standard Linux/Nouveau include path to resolve those headers and on fixed-width integer types from the included layers.

## Integration Points
- Integrated with the common `nvif_object` hierarchy and the NVIF driver operations table.
- Public declarations present: structs `nvif_device`, `nvif_object`, `nv_device_info_v0`, `nvif_fifo_runlist`, `nvif_user`, `nvif_client`; functions `nvif_device_ctor`, `nvif_device_dtor`, `nvif_device_map`, `nvif_device_time`.

## Risks
The wrapper structs embed common NVIF object state and often expose lifecycle pairs. Missing destructor calls, mismatched map/unmap handling, or stale prototype assumptions can leak object handles or leave MMIO mappings active.

## Test/Build Signals
- Build signal: protected by an include guard.
- validated by compiling the implementation files that include this declaration and by runtime paths that exercise the declared contract.

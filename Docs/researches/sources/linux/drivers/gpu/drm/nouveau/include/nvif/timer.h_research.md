# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvif/timer.h

## Purpose
Declares NVIF timer wait state and nanosecond/microsecond/millisecond polling macros.

## Important APIs/Data Structures
- Structs: `nvif_timer_wait`, `nvif_device`.
- Functions/prototypes: `nvif_timer_wait_test`.
- Macro/register families: `nvif_nsec`, `nvif_usec`, `nvif_msec`.
- Defines 3 non-guard macro entries in this header.

## Control Flow
Callers construct the wrapper object through `nvif_timer_wait_test`, invoke the declared helpers for object-specific operations, and tear it down through the matching destructor where present. The embedded `nvif_object` or parent pointer carries calls into the common NVIF object/ioctl path.

## Dependencies
- Direct includes: `nvif/os.h`.
- Relies on the standard Linux/Nouveau include path to resolve those headers and on fixed-width integer types from the included layers.

## Integration Points
- Integrated with the common `nvif_object` hierarchy and the NVIF driver operations table.
- Public declarations present: structs `nvif_timer_wait`, `nvif_device`; functions `nvif_timer_wait_test`.

## Risks
The wrapper structs embed common NVIF object state and often expose lifecycle pairs. Missing destructor calls, mismatched map/unmap handling, or stale prototype assumptions can leak object handles or leave MMIO mappings active.

## Test/Build Signals
- Build signal: protected by an include guard.
- validated by compiling the implementation files that include this declaration and by runtime paths that exercise the declared contract.

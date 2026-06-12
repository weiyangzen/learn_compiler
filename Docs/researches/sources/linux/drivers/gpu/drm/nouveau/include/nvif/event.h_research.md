# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvif/event.h

## Purpose
Declares the NVIF event wrapper, event callback contract, keep/drop return codes, and allow/block lifecycle operations.

## Important APIs/Data Structures
- Structs: `nvif_event`, `nvif_object`, `nvif_event_v0`.
- Functions/prototypes: `nvif_object_constructed`, `nvif_event_ctor_`, `nvif_event_dtor`, `nvif_event_allow`, `nvif_event_block`.
- Macro/register families: `NVIF_EVENT_KEEP`, `NVIF_EVENT_DROP`.
- Defines 2 non-guard macro entries in this header.

## Control Flow
Callers construct the wrapper object through `nvif_object_constructed`, `nvif_event_ctor_`, invoke the declared helpers for object-specific operations, and tear it down through the matching destructor where present. The embedded `nvif_object` or parent pointer carries calls into the common NVIF object/ioctl path.

## Dependencies
- Direct includes: `nvif/object.h`, `nvif/if000e.h`.
- Relies on the standard Linux/Nouveau include path to resolve those headers and on fixed-width integer types from the included layers.

## Integration Points
- Integrated with the common `nvif_object` hierarchy and the NVIF driver operations table.
- Public declarations present: structs `nvif_event`, `nvif_object`, `nvif_event_v0`; functions `nvif_object_constructed`, `nvif_event_ctor_`, `nvif_event_dtor`, `nvif_event_allow`, `nvif_event_block`.

## Risks
The wrapper structs embed common NVIF object state and often expose lifecycle pairs. Missing destructor calls, mismatched map/unmap handling, or stale prototype assumptions can leak object handles or leave MMIO mappings active.

## Test/Build Signals
- Build signal: protected by an include guard.
- validated by compiling the implementation files that include this declaration and by runtime paths that exercise the declared contract.

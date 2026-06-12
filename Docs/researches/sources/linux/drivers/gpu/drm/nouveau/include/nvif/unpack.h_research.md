# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvif/unpack.h

## Purpose
Defines helper macros for versioned NVIF argument unpacking and size validation.

## Important APIs/Data Structures
- Macro/register families: `nvif_unpack`.
- Defines 1 non-guard macro entries in this header.

## Control Flow
This header contributes object state or callback declarations consumed by neighboring NVIF helpers; runtime flow is driven by the C implementations that include this contract.

## Dependencies
- No direct includes; dependencies are supplied by the translation units that include this ABI header.

## Integration Points
- Integrated with the common `nvif_object` hierarchy and the NVIF driver operations table.
- Public declarations present: structs none declared; functions none declared.

## Risks
The wrapper structs embed common NVIF object state and often expose lifecycle pairs. Missing destructor calls, mismatched map/unmap handling, or stale prototype assumptions can leak object handles or leave MMIO mappings active.

## Test/Build Signals
- Build signal: protected by an include guard.
- validated by compiling the implementation files that include this declaration and by runtime paths that exercise the declared contract.

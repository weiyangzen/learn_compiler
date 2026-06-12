# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/msvld/base.c

## Purpose
Provides the shared MSVLD Falcon-engine constructor.

## Important APIs/Data Structures
`nvkm_msvld_new_()` accepts a Falcon function table, device metadata, and output engine pointer.

## Control Flow
The helper calls `nvkm_falcon_new_()` with enable true and Falcon base address `0x084000`.

## Dependencies
Includes `priv.h` and depends on generic NVKM Falcon construction.

## Integration Points
All MSVLD generation files call this helper with their generation-specific Falcon function tables.

## Risks
The register base `0x084000` is shared by all MSVLD variants in this set; an incorrect value breaks construction globally.

## Test/Build Signals
Runtime signal is Falcon construction at the MSVLD base address.

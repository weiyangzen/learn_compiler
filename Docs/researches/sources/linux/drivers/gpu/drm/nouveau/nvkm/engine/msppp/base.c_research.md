# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/msppp/base.c

## Purpose
Provides the shared MSPPP Falcon-engine constructor.

## Important APIs/Data Structures
`nvkm_msppp_new_()` accepts a Falcon function table, device metadata, and output engine pointer.

## Control Flow
The helper delegates to `nvkm_falcon_new_()` with enable true and Falcon base address `0x086000`.

## Dependencies
Includes `priv.h` and depends on the NVKM Falcon framework.

## Integration Points
All MSPPP generation files call this helper to construct their Falcon engine.

## Risks
The hard-coded `0x086000` base address applies to the whole MSPPP family.

## Test/Build Signals
Runtime signal is Falcon construction at the MSPPP register base. Build signal is linkage from generation wrappers.

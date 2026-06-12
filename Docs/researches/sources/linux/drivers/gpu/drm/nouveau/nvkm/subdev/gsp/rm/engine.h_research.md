# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/engine.h

## Purpose
`engine.h` declares helpers for constructing GSP-RM-backed NVKM engines and engine objects.

## Important APIs/Data Structures
It declares `nvkm_rm_engine_ctor`, `nvkm_rm_engine_new`, `nvkm_rm_engine_obj_new`, `nvkm_rm_gr_new`, `nvkm_rm_nvdec_new`, and `nvkm_rm_nvenc_new`.

## Control Flow
There is no direct flow. Implementations use these declarations to expose RM-backed engine constructors.

## Dependencies
It depends on `gpu.h` and by extension RM/GSP metadata.

## Integration Points
It is the shared header used by generic engine code and specific NVDEC/NVENC/GR wrappers.

## Risks
The declarations hide version-specific RM allocation details behind generic engine constructors; mismatches in class metadata surface as allocation failures.

## Test/Build Signals
Build signal is successful compilation of RM engine wrappers. Runtime signal is successful engine object creation from user channels.

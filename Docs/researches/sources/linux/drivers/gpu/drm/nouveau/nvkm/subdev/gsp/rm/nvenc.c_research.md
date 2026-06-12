# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/nvenc.c

## Purpose
`nvenc.c` provides a small RM-backed NVENC engine constructor.

## Important APIs/Data Structures
`nvkm_rm_nvenc_new` calls `nvkm_rm_engine_ctor` with the NVENC class from `rm->gpu->nvenc.class`. `nvkm_rm_nvenc_dtor` returns the engine object on teardown.

## Control Flow
Construction allocates a generic engine, initializes it as `NVKM_ENGINE_NVENC`, and returns it.

## Dependencies
It depends on `engine.h`, `<engine/nvenc.h>`, and RM GPU class metadata.

## Integration Points
It exposes NVENC engine support to NVKM while delegating allocation to GSP-RM.

## Risks
Incorrect class metadata prevents encoder object creation. The wrapper has no fallback if the RM API lacks NVENC allocation support.

## Test/Build Signals
Runtime signal is successful NVENC engine registration and encoder object allocation through RM.

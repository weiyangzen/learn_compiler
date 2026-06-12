# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/nvdec.c

## Purpose
`nvdec.c` provides a small RM-backed NVDEC engine constructor.

## Important APIs/Data Structures
`nvkm_rm_nvdec_new` calls `nvkm_rm_engine_ctor` with the NVDEC class from `rm->gpu->nvdec.class`. `nvkm_rm_nvdec_dtor` returns the engine object on destruction.

## Control Flow
Construction allocates a generic `nvkm_engine`, initializes it as an RM engine of type `NVKM_ENGINE_NVDEC`, and returns it to the caller.

## Dependencies
It depends on `engine.h`, `<engine/nvdec.h>`, and GPU class metadata.

## Integration Points
It lets the NVKM device expose NVDEC while GSP-RM handles actual object allocation.

## Risks
Wrong or zero NVDEC class metadata makes engine construction or user object allocation fail.

## Test/Build Signals
Runtime signal is successful NVDEC engine registration and decoder object allocation through RM.

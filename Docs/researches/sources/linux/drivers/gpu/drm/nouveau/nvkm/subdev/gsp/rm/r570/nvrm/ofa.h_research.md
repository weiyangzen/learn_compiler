# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/nvrm/ofa.h

## Purpose
Defines the R570 OFA engine allocation ABI used when Nouveau exposes the optical-flow accelerator through the RM engine framework.

## Important APIs/Data Structures
Provides the OFA allocation parameter structure consumed by `r570_ofa.c`. The payload is intentionally small and mirrors the RM object-allocation contract for the OFA class.

## Control Flow
There is no local flow. The R570 OFA engine allocator fills the structure and passes it to the generic RM object allocation path.

## Dependencies
Depends on `nvrm/nvtypes.h` and the RM engine wrapper code.

## Integration Points
Used by `r570_ofa.c` through `NV_OFA_ALLOCATION_PARAMETERS` and connected to `struct nvkm_rm_api_engine r570_ofa`.

## Risks
Even a small allocation structure is ABI-bound. Missing reserved fields or wrong size can make OFA object creation fail under firmware.

## Test/Build Signals
Compile-time use by OFA code and runtime success creating OFA RM objects are the validation points.

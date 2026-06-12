# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/nvdec.h

## Purpose
Defines the r535 NVDEC/BSP allocation payload.

## Important APIs/data structures
`NV_BSP_ALLOCATION_PARAMETERS` contains `size`, `prohibitMultipleInstances`, and `engineInstance`.

## Control flow
The header has no executable flow. `r535_nvdec_alloc()` fills this payload and submits it through the generic RM allocation path.

## Dependencies
Depends on `nvrm/nvtypes.h`. Instance numbers are derived from engine discovery/translation.

## Integration points
Used directly by `r535/nvdec.c`, which sets `size` and `engineInstance` before allocating an NVDEC RM object.

## Risks
Fields must match the firmware class ABI. Leaving `prohibitMultipleInstances` at its zeroed default is intentional in the current adapter but could become wrong if firmware behavior changes.

## Test/build signals
Build signal is successful NVDEC adapter compilation. Runtime signal is successful allocation of all advertised NVDEC instances.

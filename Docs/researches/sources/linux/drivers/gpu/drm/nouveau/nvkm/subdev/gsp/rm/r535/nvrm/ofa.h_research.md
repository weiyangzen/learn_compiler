# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/ofa.h

## Purpose
Defines the r535 OFA allocation payload.

## Important APIs/data structures
`NV_OFA_ALLOCATION_PARAMETERS` contains `size` and `prohibitMultipleInstances`.

## Control flow
No executable flow is present. The OFA adapter fills this structure and sends it via generic RM allocation.

## Dependencies
Depends on `nvrm/nvtypes.h`. OFA engine identity comes from `engine.h` and FIFO/GSP translation paths.

## Integration points
Used directly by `r535/ofa.c`, which sets only `size` before allocating the OFA object. The r535 API table exposes this through `.ofa = &r535_ofa`.

## Risks
Unlike NVDEC/NVENC/NVJPG, this payload has no engine-instance field in the listed ABI, so multi-instance OFA support depends on class/handle/RM behavior elsewhere. Default `prohibitMultipleInstances` must remain compatible with firmware.

## Test/build signals
Build signal is successful OFA adapter compilation. Runtime signal is successful OFA object allocation on GPUs advertising OFA.

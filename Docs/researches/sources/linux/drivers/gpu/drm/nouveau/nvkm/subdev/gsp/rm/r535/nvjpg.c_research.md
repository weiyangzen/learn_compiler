# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvjpg.c

## Purpose
Provides the r535 RM adapter for allocating NVJPG/NVJPEG engine objects.

## Important APIs/data structures
Exports `r535_nvjpg` as `struct nvkm_rm_api_engine`. `r535_nvjpg_alloc()` fills `NV_NVJPG_ALLOCATION_PARAMETERS` from `nvrm/nvjpg.h`.

## Control flow
The callback obtains an RM allocation payload beneath the channel object, sets `size` and `engineInstance`, then writes the allocation to GSP-RM. Errors from payload acquisition or RM allocation propagate to the caller.

## Dependencies
Uses `<rm/engine.h>` for the callback shape and `nvrm/nvjpg.h` for the firmware allocation ABI.

## Integration points
Registered in `r535_api` as `.nvjpg = &r535_nvjpg`. r535/r570 FIFO translation paths map RM NVJPEG engine identifiers to Nouveau `NVKM_ENGINE_NVJPG` instances that later use this allocator.

## Risks
Instance mapping is the key correctness risk, especially because the RM headers use both NVJPG and NVJPEG naming. Future ABI changes that make `prohibitMultipleInstances` meaningful would need explicit initialization.

## Test/build signals
Build/link validation comes from the r535 API table. Runtime validation is successful JPEG engine object allocation for advertised NVJPEG instances without RM status failures.

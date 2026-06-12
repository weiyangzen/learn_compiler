# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvenc.c

## Purpose
Provides the r535 RM adapter for allocating NVENC/MSENC engine objects.

## Important APIs/data structures
Exports `r535_nvenc` as `struct nvkm_rm_api_engine`. `r535_nvenc_alloc()` fills `NV_MSENC_ALLOCATION_PARAMETERS` from `nvrm/nvenc.h`.

## Control flow
The function allocates an RM payload with `nvkm_gsp_rm_alloc_get()`, sets the ABI `size`, writes the selected `engineInstance`, and sends the allocation with `nvkm_gsp_rm_alloc_wr()`.

## Dependencies
Depends on the generic RM engine API from `<rm/engine.h>` and the generated r535 NVENC allocation structure in `nvrm/nvenc.h`.

## Integration points
Installed into `r535_api` in `rm.c` as `.nvenc = &r535_nvenc`. FIFO/RM engine translation maps RM NVENC engine types to Nouveau NVENC instances before object allocation reaches this callback.

## Risks
The code assumes the firmware accepts a minimal payload with default `prohibitMultipleInstances`. Instance numbering must match the RM engine table; mismatches would allocate the wrong encoder instance or fail RM validation.

## Test/build signals
Build succeeds when the r535 API table links this symbol. Runtime signals are successful NVENC object allocation and use on systems whose static engine table advertises NVENC engines.

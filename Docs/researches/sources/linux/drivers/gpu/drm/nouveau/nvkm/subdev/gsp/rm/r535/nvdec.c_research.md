# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvdec.c

## Purpose
Provides the r535 RM adapter for allocating NVDEC/BSP engine objects through GSP-RM.

## Important APIs/data structures
Exports `r535_nvdec` as `struct nvkm_rm_api_engine`. Its `.alloc` callback is `r535_nvdec_alloc()`, which fills `NV_BSP_ALLOCATION_PARAMETERS` from `nvrm/nvdec.h`.

## Control flow
The allocator asks `nvkm_gsp_rm_alloc_get()` for an RM allocation payload under the channel object, using caller-provided handle/class and the output `nvkm_gsp_object`. It sets `size` to the ABI structure size, selects `engineInstance` from the requested instance, and commits with `nvkm_gsp_rm_alloc_wr()`.

## Dependencies
Depends on `<rm/engine.h>` for the engine API contract and on `nvrm/nvdec.h` for the r535 NVDEC allocation payload layout.

## Integration points
Referenced from the r535 API table in `rm.c` as `.nvdec = &r535_nvdec`. FIFO engine discovery and RM engine type translation select NVDEC instances before this allocation path is called.

## Risks
The only semantic fields initialized are `size` and `engineInstance`; any future firmware requirement for `prohibitMultipleInstances` or added fields would need a matching ABI update. Allocation failures are reported through `WARN_ON(IS_ERR(args))`, so invalid classes/handles are visible as warnings.

## Test/build signals
Compile coverage comes from inclusion in the r535 RM object list. Runtime confidence comes from successful channel/object allocation for every advertised NVDEC instance and absence of RM allocation status errors.

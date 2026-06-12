# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/client.h

## Purpose
Defines the RM root client allocation class and parameters.

## Important APIs/data structures
`NV01_ROOT` is the root client class. `NV0000_ALLOC_PARAMETERS` carries `hClient`, `processID`, and `processName` with `NV_PROC_NAME_MAX_LENGTH`.

## Control flow
No executable flow is present. Client constructors populate this payload before issuing a root allocation.

## Dependencies
Depends on `nvrm/nvtypes.h`. The r570 client constructor in the listed files uses this r535 ABI header directly.

## Integration points
`r570/client.c` calls `nvkm_gsp_rm_alloc_get()` with `NV01_ROOT`, fills `hClient` and `processID`, and writes the allocation. r535 client support uses the same conceptual RM root object contract.

## Risks
`hClient` must remain first according to the header comment and is used by allocation infrastructure. Incorrect process IDs or handles affect RM object ownership and later event lookup.

## Test/build signals
Build signal is successful client allocator compilation. Runtime signal is successful construction/destruction of `nvkm_gsp_client` objects and valid client IDs in event dispatch.

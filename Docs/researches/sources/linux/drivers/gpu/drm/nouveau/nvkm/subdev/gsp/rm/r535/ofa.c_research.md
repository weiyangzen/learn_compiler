# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/ofa.c

## Purpose
Provides the r535 RM adapter for allocating OFA engine objects.

## Important APIs/data structures
Exports `r535_ofa` as `struct nvkm_rm_api_engine`. `r535_ofa_alloc()` fills `NV_OFA_ALLOCATION_PARAMETERS` from `nvrm/ofa.h`.

## Control flow
The allocator obtains a class-specific RM payload under the channel object, sets the `size` field, and commits the allocation with `nvkm_gsp_rm_alloc_wr()`. The `inst` parameter is accepted by the generic engine callback but not encoded in this r535 payload.

## Dependencies
Depends on `<rm/engine.h>` and the r535 OFA ABI header.

## Integration points
Registered in `r535_api` as `.ofa = &r535_ofa`. FIFO engine translation can advertise OFA engines that later route object allocation through this adapter.

## Risks
Because the payload lacks an explicit engine instance field, multi-instance OFA behavior depends on RM class/handle conventions rather than local initialization. Allocation errors are warned and propagated.

## Test/build signals
Build signal is successful linkage into the r535 API table. Runtime signal is successful OFA object allocation on devices exposing OFA.

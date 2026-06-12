# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/ce.c

## Purpose
`ce.c` implements R535 copy-engine object allocation.

## Important APIs/Data Structures
`r535_ce_alloc` fills `NVC0B5_ALLOCATION_PARAMETERS` with version 1 and `NV2080_ENGINE_TYPE_COPY0 + inst`. `r535_ce` exposes this via `nvkm_rm_api_engine`.

## Control Flow
Allocation obtains a class-specific RM allocation payload under a channel object, fills copy-engine engine type, and submits it.

## Dependencies
It depends on RM engine headers, generated CE/engine definitions, and common RM allocation helpers.

## Integration Points
`nvkm_rm_engine_obj_new` dispatches CE object creation to this callback for R535 RM.

## Risks
The instance-to-engine-type calculation must match RM numbering. Bad class or instance values fail CE object creation.

## Test/Build Signals
Runtime signal is successful copy-engine object allocation for each exposed CE instance.

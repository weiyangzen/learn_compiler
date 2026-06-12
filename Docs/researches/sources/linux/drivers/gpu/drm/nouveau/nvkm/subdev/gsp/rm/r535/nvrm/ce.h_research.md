# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/ce.h

## Purpose
Defines the r535 allocation parameters for copy-engine objects.

## Important APIs/data structures
`NVC0B5_ALLOCATION_PARAMETERS` contains `version` and `engineType`, allowing a caller to identify which copy engine RM should allocate.

## Control flow
The header has no control flow. A CE allocator fills this structure and submits it through the generic RM allocation RPC path.

## Dependencies
Depends only on `nvrm/nvtypes.h`. Engine type values come from `nvrm/engine.h`.

## Integration points
The r535 API table in `rm.c` includes `.ce = &r535_ce`, and FIFO translation maps RM copy-engine types to Nouveau CE instances. This header supplies the class-specific payload for that CE allocation path.

## Risks
The structure is tiny, so correctness depends almost entirely on matching `engineType` to the RM engine table and class. Version interpretation is firmware-defined.

## Test/build signals
Build signal is CE allocator compilation against this payload. Runtime signal is successful copy-engine object allocation and channel binding for each advertised CE.

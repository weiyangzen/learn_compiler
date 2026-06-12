# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/gr.h

## Purpose
Defines r535 graphics context-buffer and promotion identifiers used by GR initialization.

## Important APIs/data structures
`NV2080_CTRL_INTERNAL_STATIC_GR_GET_CONTEXT_BUFFERS_INFO_PARAMS` contains per-GR-engine arrays of `NV2080_CTRL_INTERNAL_ENGINE_CONTEXT_BUFFER_INFO`. The header also defines engine-context property IDs and `NV2080_CTRL_GPU_PROMOTE_CTX_BUFFER_ID_*` constants.

## Control flow
No executable logic is present. GR code reads the static context-buffer table, maps each engine-context ID to Nouveau context buffer state, and later uses promotion IDs when submitting context buffers to RM.

## Dependencies
Depends on `nvrm/nvtypes.h` and includes `fifo.h` for context-promotion payload definitions.

## Integration points
`r570/gr.c` reads `NV2080_CTRL_CMD_INTERNAL_STATIC_KGR_GET_CONTEXT_BUFFERS_INFO`, extracts ZCULL context size/alignment, and calls r535 helpers to store context buffer info and promote scrubber contexts.

## Risks
Context-buffer IDs must remain aligned with firmware definitions. Incorrect size/alignment handling can corrupt GR context setup, especially for ZCULL and preemption-related buffers.

## Test/build signals
Build signal is GR adapter compilation. Runtime signals are successful GR context buffer discovery, `has_zcull_info` population, and successful graphics channel promotion/allocation.

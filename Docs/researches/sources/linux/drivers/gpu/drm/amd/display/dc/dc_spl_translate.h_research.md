# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dc_spl_translate.h

## Purpose
This header declares the two-way translation interface between DC pipe context state and SPL scaler input/output structures.

## Important APIs/Data Structures
- `translate_SPL_in_params_from_pipe_ctx(struct pipe_ctx *pipe_ctx, struct spl_in *spl_in)` fills SPL inputs from DC state.
- `translate_SPL_out_params_to_pipe_ctx(struct pipe_ctx *pipe_ctx, struct spl_out *spl_out)` copies SPL programming results back to DC scaler data.
- The API uses `struct pipe_ctx`, `struct spl_in`, and `struct spl_out`.

## Control Flow
The header has no runtime flow. It defines the adapter contract implemented by `dc_spl_translate.c` and used by scaler calculation paths.

## Dependencies
It includes `core_types.h` and `spl/spl_types.h`, tying DC internal pipe state to the SPL library's public data types.

## Integration Points
Scaler validation and programming code call these functions when delegating scaler calculations to SPL while preserving DC's `pipe_ctx` as the authoritative state container.

## Risks
Because the API mutates both SPL inputs and pipe context outputs, callers must pass initialized structures and invoke the functions in the expected order around SPL calculation.

## Test/Build Signals
Build signals are SPL type availability and prototype matches. Runtime signals include valid scaler programming after SPL calculations and unchanged behavior for unscaled or simply scaled planes.

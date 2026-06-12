# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn351/dcn351_fpu.h

## Purpose
This header declares the DCN3.51 FPU helper interface for DML bounding-box updates, DML pipe population, and z-state support decisions.

## Important APIs/data structures
The exported APIs are `dcn351_update_bw_bounding_box_fpu(struct dc *dc, struct clk_bw_params *bw_params)`, `dcn351_populate_dml_pipes_from_context_fpu(struct dc *dc, struct dc_state *context, display_e2e_pipe_params_st *pipes, enum dc_validate_mode validate_mode)`, and `dcn351_decide_zstate_support(struct dc *dc, struct dc_state *context)`.

## Control flow
The header has no executable flow. It exposes mutating FPU routines: the update function refreshes DML/DML2 bounding boxes, the populate function fills and adjusts a pipe array and returns an active pipe count, and the z-state function writes a policy result into the bandwidth context.

## Dependencies
It includes `clk_mgr.h` and relies on display core declarations for `struct dc`, `struct dc_state`, `struct clk_bw_params`, `display_e2e_pipe_params_st`, and `enum dc_validate_mode`.

## Integration points
DCN351 resource initialization and validation code include this header to call the DCN351-specific FPU implementation.

## Risks
All routines are intended for FPU-safe display-driver contexts. The header itself does not encode that requirement beyond the `_fpu` suffix, so call-site discipline is required.

## Test/build signals
Compilation catches signature drift against `dcn351_fpu.c`. Runtime signals are DCN351 mode validation, pipe population, and z-state policy behavior.

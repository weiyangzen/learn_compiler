# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn35/dcn35_fpu.h

## Purpose
This header declares the DCN3.5 FPU helper interface for watermark table setup, DML bounding-box updates, DML pipe population, and z-state support decisions.

## Important APIs/data structures
The exported APIs are `dcn35_build_wm_range_table_fpu(struct clk_mgr *clk_mgr)`, `dcn35_update_bw_bounding_box_fpu(struct dc *dc, struct clk_bw_params *bw_params)`, `dcn35_populate_dml_pipes_from_context_fpu(struct dc *dc, struct dc_state *context, display_e2e_pipe_params_st *pipes, enum dc_validate_mode validate_mode)`, and `dcn35_decide_zstate_support(struct dc *dc, struct dc_state *context)`.

## Control flow
The header has no executable control flow. It defines the call boundary into FPU-protected implementation code, with pipe population returning a pipe count and the other routines mutating state through their pointer arguments.

## Dependencies
It includes `clk_mgr.h`, relying on surrounding display headers for `struct dc`, `struct dc_state`, `display_e2e_pipe_params_st`, and `enum dc_validate_mode`. The implementation asserts FPU availability, so callers must use the driver's FPU guard convention.

## Integration points
DCN35 resource and validation code include this header to refresh DML state, translate context pipes into DML inputs, and set z-state support in the bandwidth context.

## Risks
The header exposes a stubbed implementation for watermark range table setup, so the presence of the declaration does not imply complete behavior. The APIs mutate complex shared display state and should not be treated as pure calculations.

## Test/build signals
Builds catch declaration/definition drift. Runtime validation should exercise update, pipe-populate, and z-state calls under DCN35 hardware or emulated resource contexts.

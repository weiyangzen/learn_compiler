# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn314/dcn314_fpu.h

## Purpose

This header declares the DCN 3.14 floating-point DML integration APIs and exposes DCN314-specific buffer sizing constants. It is the public boundary for updating the bandwidth bounding box and for populating DML pipe parameters from a display context.

## Important APIs/data structures

- `DCN3_14_DEFAULT_DET_SIZE` and `DCN3_14_MAX_DET_SIZE` define the default and maximum detile buffer size as 384 KB.
- `DCN3_14_MIN_COMPBUF_SIZE_KB` defines a 128 KB minimum compression buffer size.
- `DCN3_14_CRB_SEGMENT_SIZE_KB` defines a 64 KB config return buffer segment size.
- `dcn314_update_bw_bounding_box_fpu(struct dc *dc, struct clk_bw_params *bw_params)` updates DCN314 DML SoC/IP limits from clock and bandwidth parameters.
- `dcn314_populate_dml_pipes_from_context_fpu(struct dc *dc, struct dc_state *context, display_e2e_pipe_params_st *pipes, enum dc_validate_mode validate_mode)` fills DML pipe parameters for validation and returns the active pipe count.

## Control flow

The header contains declarations only. Consumers include it to call the FPU-only DCN314 setup functions after FPU access has been enabled by the caller. The populate function is expected to be called before DML validation, while the bounding-box function initializes or refreshes DML clock and SoC limits.

## Dependencies

The header depends on externally visible definitions of `struct dc`, `struct clk_bw_params`, `struct dc_state`, `display_e2e_pipe_params_st`, and `enum dc_validate_mode`. It intentionally does not include their defining headers, so integration files must already have the display core and DML type context in scope.

## Integration points

This file is used by DCN314 resource and validation code that needs to invoke floating-point DML paths. The constants are consumed by the implementation to seed or cap detile and compression-related buffer sizing. The declared functions connect display core state and SMU-provided clock tables to DML's DCN314 project model.

## Risks

- The APIs require FPU-safe calling context; callers that invoke them outside the display driver's FPU guard discipline risk kernel FPU misuse.
- The constants encode hardware assumptions. Changing them without matching the implementation and validation tables can produce incorrect mode support results.
- Because type definitions are not included here, include-order regressions can appear when moving callers.

## Test/build signals

Compilation should verify that callers have the required type definitions and that the DCN314 implementation matches the prototypes. Runtime validation should exercise bandwidth bounding box updates with default and SMU-provided clock tables, plus pipe population for single-display, multi-display, upscaled, HostVM, immediate-flip, DSC, and ODM policy cases.

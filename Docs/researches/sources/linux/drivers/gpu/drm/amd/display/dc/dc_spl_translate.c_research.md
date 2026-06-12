# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dc_spl_translate.c

## Purpose
This file translates AMD DC pipe context scaler state into SPL library input structures and copies SPL output programming data back into DC scaler data.

## Important APIs/Data Structures
- Public functions are `translate_SPL_in_params_from_pipe_ctx` and `translate_SPL_out_params_to_pipe_ctx`.
- Static conversion helpers copy between `rect` and `spl_rect`, `scaling_taps` and `spl_taps`, SPL fixed-point ratio/init formats and DC fixed-point structs, and DC pixel formats and SPL pixel formats.
- Generation-specific `spl_callbacks` are selected for DCN2, DCN3.2, and DCN4.01/4.2 line-buffer partition calculations.
- Inputs are gathered from `pipe_ctx`, `dc_plane_state`, `dc_stream_state`, `scl_data`, stream timing, DC debug/config knobs, and resource slice helpers.

## Control Flow
Input translation selects SPL callbacks by `dce_version`, copies plane and stream rectangles, derives MPC/ODM slice information, sets output sizes, transfers scaler quality, interprets EASF/sharpness/linear-light/cositing debug overrides, copies transfer-function metadata, and marks HDR/fullscreen context. Output translation copies SPL recout, ratios, viewport, chroma viewport, taps, and filter inits back into `pipe_ctx->plane_res.scl_data`.

## Dependencies
The file includes `dc_spl_translate.h` and DPP headers for `dscl*_spl_calc_lb_num_partitions`. It depends on resource helpers, fixed-point helpers, `dm_helpers_is_hdr_on`, SPL data structures, and DC debug/config fields.

## Integration Points
This is the adapter between DC resource/pipe state and the SPL scaler calculation library. It directly feeds DPP/DSCL programming through `scl_data` and therefore sits in the validation/programming path for scaling, sharpening, ODM, and MPC slice handling.

## Risks
The translation contains many one-to-one field mappings and fixed-point shifts; off-by-one tap conversions or wrong fixed-point interpretation can degrade scaling quality or program invalid scaler ratios. Debug override precedence for EASF, sharpness, LLS, and cositing can also alter behavior globally during testing.

## Test/Build Signals
Build signals are compatibility with SPL and DPP callback signatures. Runtime signals include correct viewport/recout programming, stable scaling across rotations and split pipes, expected sharpening/EASF behavior, and no assertion or corruption in scaled modes.

# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dpp/dcn30/dcn30_dpp.c

## Purpose
This file implements the DCN 3.0 Display Pipe Processor operations that are not isolated to the color-management helper file: state reads, post-scaler CSC programming, converter setup, cursor attributes, scaler tap selection, blend/shaper/3D LUT programming, deferred memory power-down, and `dpp3_construct`. It provides the `dcn30_dpp_funcs` vtable used by higher display code through `struct dpp`.

## Important APIs and Data Structures
- Public entry points include `dpp30_read_state`, `dpp30_read_reg_state`, `dpp3_program_post_csc`, `dpp3_set_pre_degam`, `dpp3_cnv_setup`, `dpp3_set_cursor_attributes`, `dpp3_get_optimal_number_of_taps`, `dpp3_construct`, and `dpp3_should_bypass_post_csc_for_colorspace`.
- Internal LUT helpers manage BLNDGAM, SHAPER, and 3DLUT RAM A/B selection using `enum dc_lut_mode`, `struct pwl_params`, `struct pwl_result_data`, and `struct tetrahedral_params`.
- `struct dcn3_dpp` supplies register addresses, shifts, masks, and base `struct dpp`; register access flows through `REG_*` helper macros.
- `dcn30_dpp_funcs` wires the generic DPP interface to DCN3 implementations and inherited DCN1/DCN2 helpers such as `dpp1_dscl_set_scaler_manual_scale`, `dpp1_full_bypass`, and `dpp2_cnv_set_alpha_keyer`.

## Control Flow
- Construction initializes base context, instance, function table, caps table, and register metadata.
- Format setup programs CNVC format registers, alpha handling, optional two-bit alpha LUT, pre-dealpha/pre-realpha defaults, and post CSC selection. Custom input CSC matrices are copied into an `out_csc_color_matrix`; otherwise predefined color-space matrices are selected.
- Post CSC and gamut-related LUT blocks use double buffering: read current mode, program the inactive RAM/register set, then switch the hardware selection for a frame-boundary update.
- Tap selection derives defaults from scale ratios, validates against line-buffer capacity through `dpp->caps->dscl_calc_lb_num_partitions`, clamps taps to supported limits, and collapses identity ratios to one tap unless debug forces scaling.
- BLNDGAM, SHAPER, and 3DLUT programming all support bypass on null input, power up memory before writes, program register metadata and LUT data, then select the programmed RAM. Deferred update later powers down memories only after bypass latches.

## Dependencies
- Includes `dm_services.h`, `core_types.h`, `reg_helper.h`, `dcn30/dcn30_dpp.h`, `basics/conversion.h`, and `dcn30/dcn30_cm_common.h`.
- Depends on common color helpers such as `cm_helper_program_color_matrices`, `cm_helper_program_gamcor_xfer_func`, and `is_rgb_equal`.
- Depends on DC fixed-point helpers from `basics/conversion.h` and `dc_fixpt_*` APIs for ratios and LUT scaling.
- Relies on debug/capability flags in `dpp_base->ctx->dc`, especially `enable_mem_low_power`, `always_scale`, `max_downscale_src_width`, and `optimized_required`.

## Integration Points
- `dpp3_construct` is called by resource construction for DCN3 DPP instances and exposes the vtable to the display core.
- DCN3.2, DCN3.5, DCN4.01, and DCN4.2 code reuse many APIs from this file by assigning them in their own vtables.
- The scaler tap API is used before DSCL programming to ensure downstream scaler setup has valid tap counts.
- State-read functions feed diagnostics, debug state dumps, and register snapshots.

## Risks
- Register programming is highly order-sensitive: selecting a LUT before writing all control points can cause visible color corruption.
- Null `params` intentionally means bypass for multiple LUT APIs, so callers must distinguish disabled color processing from failed programming.
- `dpp3_cnv_setup` force-disables cursor for selected YCrCb 4:2:0 formats; format table changes can regress cursor visibility.
- Deferred power-down assumes mode-current fields latched bypass before memory is forced off; missed vupdate sequencing can trip assertions or leave memory powered.
- The code contains duplicate-looking statements and legacy comments; cleanup should avoid changing hardware sequencing without validation.

## Test and Build Signals
- Build signal is AMD DC kernel compilation with `CONFIG_DRM_AMD_DC`; compile failures usually appear as missing register fields, incompatible vtable signatures, or undefined helper symbols.
- Runtime validation should cover RGB, FP16, RGBE, 4:2:0, YCbCr, cursor, identity scaling, downscaling, and color pipeline combinations.
- Useful debug signals include DPP register state reads, LUT mode-current fields, `optimized_required`, and assertions in line-buffer/tap validation.

# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dpp/dcn10/dcn10_dpp_cm.c

## Purpose

This file implements DCN10 DPP color-management programming. It controls gamut remap, output CSC, regamma, input CSC, bias/scale, degamma, input gamma LUT, full bypass, and HDR multiplier programming through register helper macros.

The implementation is hardware-facing and centered on programming register sequences from already-prepared matrix and transfer-function data. It does not compute the color curves itself; it marshals shared display color structures into the DCN10 register layout.

## Important APIs and Data Structures

- `dpp1_cm_set_gamut_remap()` converts software gamut adjustment matrices into hardware register values and programs the gamut-remap matrix.
- `dpp1_cm_get_gamut_remap()` reads the active gamut-remap matrix back and converts it into `fixed31_32` values.
- `dpp1_cm_set_output_csc_default()` finds a canned color matrix for a `dc_color_space` and programs output CSC.
- `dpp1_cm_set_output_csc_adjustment()` programs a caller-supplied output CSC matrix.
- `dpp1_cm_program_regamma_lut()`, `dpp1_cm_configure_regamma_lut()`, `dpp1_cm_program_regamma_luta_settings()`, and `dpp1_cm_program_regamma_lutb_settings()` write regamma PWL data and RAM A/B region settings.
- `dpp1_program_input_csc()` selects a table or explicit input CSC matrix and double-buffers it through ICSC or COMA storage.
- `dpp1_program_bias_and_scale()` writes per-channel bias and scale fields.
- `dpp1_power_on_degamma_lut()`, `dpp1_set_degamma()`, `dpp1_degamma_ram_select()`, `dpp1_program_degamma_lut()`, and `dpp1_set_degamma_pwl()` manage degamma modes and PWL RAM updates.
- `dpp1_program_input_lut()` programs the 256-entry input gamma LUT.
- `dpp1_full_bypass()` forces converter and CM bypass state for a basic ARGB8888 path.
- `dpp1_set_hdr_multiplier()` writes `CM_HDR_MULT_COEF`.
- Key data structures include `struct dcn10_dpp`, `struct color_matrices_reg`, `struct xfer_func_reg`, `struct pwl_params`, `struct pwl_result_data`, `struct dpp_grph_csc_adjustment`, and `struct dc_gamma`.

## Control Flow

Gamut remap flow:

1. `dpp1_cm_set_gamut_remap()` checks `adjust->gamut_adjust_type`.
2. Non-software modes force bypass by programming `CM_GAMUT_REMAP_MODE` to zero.
3. Software mode converts twelve `fixed31_32` matrix entries into hardware register values.
4. `program_gamut_remap()` writes the selected matrix register set and enables the selected mode.

Output CSC flow:

1. Default mode finds a predefined matrix from the requested color space.
2. Adjustment mode accepts preformatted register values.
3. `dpp1_cm_program_color_matrix()` reads debug status to determine the currently active OCSC mode.
4. It writes the alternate matrix bank (`CM_OCSC_*` or `CM_COMB_*`) and switches `CM_OCSC_MODE`, giving frame-boundary double buffering.

Degamma PWL flow:

1. `dpp1_set_degamma_pwl()` powers degamma memory and enables the CM block.
2. It checks which degamma RAM is active.
3. It writes transfer-function region settings to the inactive RAM.
4. It streams PWL RGB and delta entries through `CM_DGAM_LUT_DATA`.
5. It switches `CM_DGAM_LUT_MODE` to the newly programmed RAM.

Input gamma flow:

1. `dpp1_program_input_lut()` powers shared LUT memory and enables CM.
2. It chooses RAM A or B based on current IGAM usage.
3. It programs LUT format, input format, write mask, and index.
4. It streams rounded red, green, and blue entries.
5. It disables shared memory and selects the just-written IGAM RAM.

## Dependencies

- Includes `dm_services.h`, `core_types.h`, `reg_helper.h`, `dcn10/dcn10_dpp.h`, `basics/conversion.h`, and `dcn10/dcn10_cm_common.h`.
- Uses `REG_SET`, `REG_UPDATE`, `REG_GET`, `REG_SEQ_*`, `BREAK_TO_DEBUGGER`, and related register-helper macros.
- Uses color helpers `cm_helper_program_color_matrices()`, `cm_helper_read_color_matrices()`, and `cm_helper_program_xfer_func()`.
- Uses conversion helpers `convert_float_matrix()`, `convert_hw_matrix()`, `find_color_matrix()`, and `dc_fixpt_round()`.
- Depends on shared matrix table `dpp_input_csc_matrix`.

## Integration Points

- Exported functions are declared in `dcn10_dpp.h` and can be installed into DCN10 or reused by later DPP function tables.
- `dcn20_dpp_cm.c` reuses DCN10 degamma region-setting functions and RAM select helpers for DCN20 PWL degamma.
- `dcn201_dpp.c` uses `dpp1_program_input_csc()` and `dpp1_cm_set_gamut_remap()` in its DCN201-specific function table.
- The file expects `struct dcn10_dpp` register, shift, and mask tables to be initialized before any operation.

## Risks

- Double-buffer selection relies on debug/status register values. If status encoding changes or is stale, the code may write the wrong bank or switch unexpectedly.
- `dpp1_program_input_lut()` assumes a 256-entry input gamma path and notes that higher input precision will be truncated.
- `dpp1_cm_program_color_matrix()` breaks to debugger on `NULL` register values but otherwise has no runtime recovery.
- Several loops stream unbounded caller-supplied `num` or `gamma->num_entries` entries to hardware registers; correctness depends on upstream validation.
- Memory power control is split across shared CM memory and individual LUT state. Incorrect sequencing can produce lost writes or stale LUT selection.
- `dpp1_full_bypass()` handles both `CM_BYPASS_EN` and `CM_BYPASS` depending on mask presence, making field-table correctness important.

## Test and Build Signals

- Compile coverage should validate all referenced CM, CSC, LUT, and debug fields are present in the DCN10 field tables.
- Unit or register-mock tests should verify A/B RAM alternation for degamma, regamma, input CSC, and output CSC.
- Color smoke tests should cover bypass, canned CSC, custom CSC, gamut-remap bypass, software gamut remap, degamma ROM modes, user PWL degamma, and input LUT programming.
- Readback tests should check `dpp1_cm_get_gamut_remap()` returns bypass for mode zero and reconstructs matrix values for active software remap.

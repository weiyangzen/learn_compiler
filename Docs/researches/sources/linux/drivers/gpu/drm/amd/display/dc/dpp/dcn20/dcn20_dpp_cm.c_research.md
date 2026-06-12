# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dpp/dcn20/dcn20_dpp_cm.c

## Purpose

This file implements DCN20 DPP color-management programming. It extends the DCN10-style degamma, input CSC, and gamut-remap paths with DCN20 blend gamma, shaper LUT, and 3D LUT programming.

The file is organized around hardware RAM bank management. Most programmable color blocks use bypass, RAM A, or RAM B modes; updates are written to the inactive bank and then selected for display.

## Important APIs and Data Structures

- `dpp2_set_degamma()` selects bypass, hardware sRGB, hardware xvYCC, or user PWL degamma.
- `dpp2_set_degamma_pwl()` programs user PWL degamma using DCN20 RAM status and DCN10 region-setting helpers.
- `dpp2_cm_set_gamut_remap()` and `dpp2_cm_get_gamut_remap()` program and read gamut-remap matrices with A/B coefficient banks.
- `dpp2_program_input_csc()` programs input CSC from predefined color-space tables or caller-supplied matrix data using A/B banks.
- `dpp20_program_blnd_lut()` programs the blend-gamma PWL LUT and its RAM A/B transfer-function metadata.
- `dpp20_program_shaper()` programs the shaper PWL LUT and its RAM A/B region metadata.
- `dpp20_program_3dlut()` programs tetrahedral 3D LUT data in 17x17x17 or 9x9x9 form and 12-bit or 10-bit channel mode.
- `dpp2_set_hdr_multiplier()` writes `CM_HDR_MULT_COEF`.
- Internal helpers include bank-status readers, LUT configurators, PWL streamers, region-field mappers, and 3D LUT RAM selectors.
- Key structures include `struct dcn20_dpp`, `struct pwl_params`, `struct pwl_result_data`, `struct tetrahedral_params`, `struct dc_rgb`, `struct color_matrices_reg`, and `struct xfer_func_reg`.

## Control Flow

Degamma PWL flow:

1. Power degamma memory through the DCN10 helper.
2. Enable the CM block, honoring the debug CM-bypass flag.
3. Read active degamma RAM from `CM_DGAM_CONFIG_STATUS`.
4. Program region settings into the inactive RAM using DCN10 RAM A/B helpers.
5. Stream PWL RGB and delta data into `CM_DGAM_LUT_DATA`.
6. Select the newly programmed RAM.

Gamut-remap flow:

1. Non-software adjustments bypass gamut remap.
2. Software matrices are converted from fixed point to hardware matrix entries.
3. Current gamut-remap bank is read through indexed debug/status registers.
4. The inactive A or B coefficient set is programmed.
5. `CM_GAMUT_REMAP_MODE` switches to the programmed bank.

Input CSC flow:

1. Bypass requests set `CM_ICSC_MODE` to zero.
2. Otherwise, choose either caller-provided matrix values or a predefined table for the requested color space.
3. Read current ICSC bank through indexed debug/status registers.
4. Program the inactive ICSC A or B matrix registers.
5. Switch `CM_ICSC_MODE` to that bank.

Blend and shaper LUT flow:

1. `NULL` parameters bypass the target block and return `false`.
2. Current RAM mode is read from configuration status.
3. The next mode alternates between RAM A and RAM B.
4. The selected write bank and write mask are configured.
5. Region metadata is programmed for the selected bank.
6. PWL data is streamed.
7. The target LUT mode is switched to the newly programmed bank and the function returns `true`.

3D LUT flow:

1. `NULL` parameters bypass the 3D LUT.
2. Current mode, bit depth, and LUT size are read.
3. The next bank alternates between RAM A and RAM B.
4. Requested LUT size and channel bit depth come from `tetrahedral_params`.
5. Four RAM selection masks are programmed in sequence for the four tetrahedral LUT arrays.
6. Each array is streamed using either packed 12-bit pair writes or packed 10-bit 30-bit writes.
7. `CM_3DLUT_MODE` selects the programmed bank and size.

## Dependencies

- Includes `dm_services.h`, `core_types.h`, `reg_helper.h`, `dcn20/dcn20_dpp.h`, `basics/conversion.h`, and `dcn10/dcn10_cm_common.h`.
- Reuses DCN10 helpers for degamma power, degamma transfer-function region programming, and degamma RAM select.
- Uses shared color-matrix helpers and conversion helpers.
- Uses indexed register access through `IX_REG_GET` for status/debug reads.
- Consumes shared color-space matrix table `dpp_input_csc_matrix`.

## Integration Points

- APIs are declared in `dcn20_dpp.h`.
- `dcn20_dpp.c` installs these functions in `dcn20_dpp_funcs`.
- `dcn201_dpp.c` reuses the DCN20 degamma, blend LUT, shaper LUT, 3D LUT, HDR multiplier, gamut readback, and alpha/keyer-related functions through its function table.
- `dpp20_read_state()` in `dcn20_dpp.c` reads back several modes programmed here.

## Risks

- RAM status encodings drive A/B alternation. If status values are misread or change, updates can overwrite the active bank or select the wrong bank.
- `dpp20_set_3dlut_mode()` accepts a color-channel bit-depth argument but does not use it directly; bit depth is controlled in the RAM select path.
- `dpp20_set3dlut_ram12()` processes entries two at a time and reads `lut[i + 1]`; odd entry counts would overrun caller data.
- Shaper region programming is manually unrolled across many region registers, which is error-prone and hard to audit for A/B symmetry.
- Blend, shaper, and 3D LUT programming loops trust caller-provided `hw_points_num` and array sizes.
- The debug `cm_in_bypass` flag makes `dpp2_enable_cm_block()` intentionally leave the CM block in bypass, which can make color-programming calls appear ineffective.

## Test and Build Signals

- Compile coverage should validate DCN20-specific CM fields for blend gamma, shaper, 3D LUT, alternate gamut remap, and alternate input CSC.
- Register-mock tests should verify all programmable blocks bypass on `NULL` parameters and alternate RAM banks on repeated calls.
- 3D LUT tests should cover 17x17x17 and 9x9x9 sizes, 10-bit and 12-bit channel paths, and four RAM-mask writes.
- Matrix tests should cover input CSC table lookup, custom input CSC, gamut remap set/get, and bypass states.
- PWL tests should confirm blend/shaper/degamma write masks, index resets, region settings, PWL stream order, and final mode selection.

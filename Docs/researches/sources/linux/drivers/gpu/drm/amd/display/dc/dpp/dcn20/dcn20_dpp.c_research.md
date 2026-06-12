# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dpp/dcn20/dcn20_dpp.c

## Purpose

This file implements DCN20 DPP construction, converter setup, state readback, output-buffer power control, line-buffer partition calculations, alpha keyer programming, cursor attributes, and the DCN20 DPP function table.

It adapts the generic DPP interface to DCN20 hardware while reusing several DCN10 scaler and color helper entry points where the programming model remains compatible.

## Important APIs and Data Structures

- `dpp20_read_state()` reads current DPP enable, degamma, shaper, 3D LUT, and blend-gamma state into `struct dcn_dpp_state`.
- `dpp2_power_on_obuf()` controls shared CM, OBUF, and DSCL memory power bits.
- `dpp2_dummy_program_input_lut()` is a no-op placeholder used in the function table.
- `dpp2_cnv_setup()` maps `enum surface_pixel_format` to CNVC pixel-format codes, alpha enable, color-space defaults, 2-bit alpha LUT settings, cursor disable policy, and input CSC programming.
- `dscl2_calc_lb_num_partitions()` computes DCN20 line-buffer partitions for normal scaler data.
- `dscl2_spl_calc_lb_num_partitions()` computes the same partition model for `struct spl_scaler_data`.
- `dpp2_cnv_set_alpha_keyer()` writes color-keyer enable, mode, and channel ranges.
- `dpp2_set_cursor_attributes()` programs cursor mode, expansion, ROM degamma, and mono cursor colors.
- `oppn20_dummy_program_regamma_pwl()` is a no-op placeholder for regamma PWL.
- `dpp2_construct()` initializes `struct dcn20_dpp`, its base function table, caps, register tables, and line-buffer metadata.
- `dcn20_dpp_funcs` and `dcn20_dpp_cap` are the central integration structures.

## Control Flow

Construction flow:

1. `dpp2_construct()` stores context, instance id, function table, and capability table into `dpp->base`.
2. It stores register, shift, and mask table pointers.
3. It advertises 18, 24, 30, and 36 bpp line-buffer depth support.
4. It initializes line-buffer bits-per-entry and total entry count from common constants.

Converter setup flow:

1. Program CNVC bypass and expansion mode.
2. Force default format-conversion behavior for `FORMAT_CNV16`, MSB alignment, and clamp fields.
3. Switch on `surface_pixel_format` to choose hardware pixel format, alpha enable, default color space, input CSC select, cursor disable, and whether a 2-bit alpha LUT applies.
4. Override the default color space when `input_color_space` is supplied.
5. Program the 2-bit alpha LUT for 10-bit formats when caller data is available.
6. Write CNVC surface pixel format and alpha enable.
7. Program adjusted or table-based input CSC through `dpp2_program_input_csc()`.
8. Disable cursor registers for selected video formats.
9. Power on OBUF-related memory.

Line-buffer partition flow:

1. Pick the smaller of viewport width and recout width for luma and chroma.
2. Guard zero widths by treating them as one pixel.
3. Compute memory line sizes using six pixels per partition unit.
4. Select DCN20 memory sizes for the requested `LB_MEMORY_CONFIG_*`.
5. Limit luma partitions by alpha partitions when alpha is enabled.
6. Clamp Y and chroma partition counts to 64.

## Dependencies

- Includes `dm_services.h`, `core_types.h`, `reg_helper.h`, `dcn20/dcn20_dpp.h`, and `basics/conversion.h`.
- Uses DCN20 color APIs from `dcn20_dpp_cm.c`, including degamma, gamut remap, input CSC, blend LUT, shaper LUT, 3D LUT, and HDR multiplier functions.
- Reuses DCN10 APIs declared in `dcn10_dpp.h`, including scaler programming, tap selection, full bypass, cursor position, optional cursor attributes, DPP clock control, and reset.
- Uses register helper macros for direct hardware programming.

## Integration Points

- `dcn20_dpp_funcs` is the object interface consumed by higher-level DC code after construction.
- The scaler entry uses `dpp1_dscl_set_scaler_manual_scale()` but the caps table routes line-buffer math to `dscl2_calc_lb_num_partitions()`.
- `dpp2_cnv_setup()` connects surface programming to `dpp2_program_input_csc()` and memory power-up.
- `dpp20_read_state()` is useful for diagnostics and validation of LUT modes after calls into `dcn20_dpp_cm.c`.
- `dcn201_dpp.c` reuses several functions from this file while supplying its own constructor and converter setup.

## Risks

- Pixel-format mapping is a dense switch with numeric hardware codes. Incorrect codes directly corrupt surface interpretation.
- Some formats force cursor disable because of format or hardware limitations. Missing a format can leave an unsupported cursor path active.
- `dpp2_cnv_setup()` ignores custom `input_csc_color_matrix` when no adjustment is enabled, relying on predefined tables.
- Dummy input-LUT and regamma functions mean callers expecting those operations on DCN20 through this function table will silently get no hardware programming.
- Line-buffer partition constants differ from DCN10 and are hardcoded. ASIC-specific changes require updating this file or caps routing.
- `dpp2_power_on_obuf()` writes multiple memory controls together; low-power sequencing bugs can affect CM, OBUF, and DSCL at once.

## Test and Build Signals

- Compile/link signals should confirm every function table member resolves, including reused DCN10 symbols and DCN20 CM symbols.
- Surface-format tests should verify each switch case sets expected pixel-format code, alpha enable, CSC selection, and cursor disable policy.
- Register-mock tests should cover alpha keyer fields, 2-bit alpha LUT programming, cursor ROM enable, and OBUF memory toggles.
- Partition tests should cover configs 0 through 3, alpha on/off, zero widths, 420 luma/chroma sizing, and the 64-partition clamp.
- State readback tests should compare `dpp20_read_state()` outputs against programmed degamma, shaper, 3D LUT, and blend LUT modes.

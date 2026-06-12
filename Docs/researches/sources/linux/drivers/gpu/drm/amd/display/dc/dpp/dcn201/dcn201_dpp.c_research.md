# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dpp/dcn201/dcn201_dpp.c

## Purpose

This file implements the DCN201 DPP variant. It provides DCN201-specific converter setup, tap selection, function-table wiring, capability wiring, and construction while reusing much of the DCN10 and DCN20 DPP implementation surface.

DCN201 is treated as close to DCN20 in register shape and color features, but it uses DCN10-style input CSC selection in its converter path and has a generation-specific optimal tap selector.

## Important APIs and Data Structures

- `dpp201_cnv_setup()` maps surface pixel formats to CNVC pixel-format codes, alpha enable, default color space, input CSC selection, optional 2-bit alpha LUT programming, and cursor disable behavior.
- `dpp201_get_optimal_number_of_taps()` chooses luma and chroma scaler tap counts from ratios, caller-provided taps, debug flags, and hardware restrictions.
- `dpp201_construct()` initializes `struct dcn201_dpp`, base context, instance id, function table, caps, register metadata, supported line-buffer depths, and line-buffer constants.
- `dcn201_dpp_funcs` maps the generic DPP interface to a mixture of DCN201-local, DCN20, and DCN10 functions.
- `dcn201_dpp_cap` advertises float DSCL processing and routes line-buffer partition math to `dscl2_calc_lb_num_partitions()`.
- `IDENTITY_RATIO()` compares fixed-point scale ratios against exact 1.0 in u3.19 format.

## Control Flow

Converter setup flow:

1. Program CNVC bypass and expansion mode.
2. Force default format conversion, MSB alignment, and clamp fields.
3. Switch on `surface_pixel_format` to choose hardware pixel format, alpha enable, default color space, input CSC select, cursor-disable behavior, and 2-bit alpha use.
4. Override default color space if `input_color_space` is nonzero.
5. Program the 2-bit alpha LUT for applicable 10-bit formats when caller data exists.
6. Write CNVC surface pixel format and alpha enable.
7. Program input CSC through `dpp1_program_input_csc()` using the selected color space and DCN10 input-CSC enum.
8. Disable both cursor control paths for formats that require it.
9. Power on OBUF-related memory through `dpp2_power_on_obuf()`.

Tap-selection flow:

1. Reject unsupported FP16 scaling when fixed-format DSCL processing would be required.
2. Reject downscale source widths above the debug `max_downscale_src_width` limit when configured.
3. Clamp ratios exactly equal to 8.0 down by one fixed-point unit because programming ratio 8 is unsupported.
4. Use caller-provided taps when nonzero.
5. Otherwise, choose 8 or 4 luma taps for high ratios, and 4 or 2 chroma taps depending on chroma ratio.
6. Force unsupported odd chroma horizontal taps down by one, except tap count 1.
7. When `always_scale` is not set, identity luma and chroma ratios use one tap.

Construction flow:

1. Store base context, instance id, function table, and caps.
2. Store DCN201 register, shift, and mask table pointers.
3. Advertise 18, 24, and 30 bpp line-buffer depth support.
4. Store common line-buffer entry size and count.

## Dependencies

- Includes `dm_services.h`, `core_types.h`, `reg_helper.h`, `dcn201/dcn201_dpp.h`, and `basics/conversion.h`.
- Uses DCN20 APIs including state read, degamma, blend LUT, shaper LUT, 3D LUT, alpha keyer, cursor attributes, OBUF power, HDR multiplier, and line-buffer partition math.
- Uses DCN10 APIs including scaler programming, gamut remap, input CSC, full bypass, cursor position, optional cursor attributes, DPP clock control, and reset.
- Relies on fixed-point helpers `dc_fixpt_u3d19()` and `dc_fixpt_ceil()`.

## Integration Points

- `dcn201_dpp_funcs` is the primary integration table for higher-level DPP users.
- Scaler programming is shared with DCN10 through `dpp1_dscl_set_scaler_manual_scale()`, but line-buffer capacity is DCN20-style through `dscl2_calc_lb_num_partitions()`.
- Color advanced features are shared with DCN20: degamma PWL, blend LUT, shaper LUT, 3D LUT, and HDR multiplier.
- Gamut remap setup uses `dpp1_cm_set_gamut_remap()`, while gamut readback uses `dpp2_cm_get_gamut_remap()`, making this variant a hybrid of DCN10 and DCN20 color behavior.
- The converter path explicitly calls `dpp1_program_input_csc()` rather than the DCN20 input CSC function.

## Risks

- The file mixes DCN10 and DCN20 APIs. Any assumption that DCN201 is purely one generation can route CSC or gamut logic incorrectly.
- `input_csc_color_matrix` is accepted by `dpp201_cnv_setup()` but not used for custom CSC programming; the function always passes `NULL` table entry to `dpp1_program_input_csc()`.
- Ratio clamping for exactly 8.0 mutates `scl_data` in place. Callers must tolerate this side effect.
- Tap defaulting assumes ratios above a ceil of 4 need more taps. Quality or bandwidth tuning changes may need corresponding updates here.
- Construction advertises no 36 bpp line-buffer support, unlike DCN20. Shared callers must respect the capability difference.
- Cursor disabling depends on the format switch. Missing or newly added video formats may leave cursor state inconsistent.

## Test and Build Signals

- Compile/link checks should validate the hybrid function table resolves all DCN10 and DCN20 symbols.
- Surface-format tests should cover every switch case, including 2-bit alpha LUT formats and cursor-disabled formats.
- Tap-selection tests should cover caller-provided taps, zero taps, exact 8.0 ratios, identity ratios with and without `always_scale`, odd chroma horizontal taps, FP16 rejection, and max downscale width rejection.
- Constructor tests should verify caps, supported line-buffer depths, function table pointer, register metadata pointers, and line-buffer constants.
- Integration tests should specifically exercise input CSC and gamut remap on DCN201 because those paths use mixed-generation helpers.

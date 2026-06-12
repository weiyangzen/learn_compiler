# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dpp/dcn42/dcn42_dpp.c

## Purpose
This file implements the DCN4.2 DPP adapter. It reuses DCN4.01 scaler and cursor behavior, adds CM histogram control/read support, provides a DCN4.2 converter setup variant, defines the DCN4.2 function/capability tables, and constructs `struct dcn42_dpp`.

## Important APIs and Data Structures
- Public API is `dpp42_construct`.
- Internal histogram APIs are `dpp42_dpp_cm_hist_control`, `dpp42_dpp_cm_hist_read`, and `get_hist_rgb_luma_coefs`.
- Internal `dpp42_dpp_setup` maps surface formats to DCN4.2 CNVC registers and uses split `ALPHA_2BIT_LUT01`/`ALPHA_2BIT_LUT23` registers.
- `dcn42_dpp_funcs` assigns DCN4.01 scaler and cursor hooks, DCN3 color hooks, DCN3.5 clock/bias hooks, and DCN4.2 histogram hooks.
- `dcn42_dpp_cap` exposes float DSCL processing, `max_lb_partitions = 63`, and `dscl401_calc_lb_num_partitions`.

## Control Flow
- Histogram control writes tap point, enabled channels, source selections, channel crossbar, format, and read mask. If source 2 is RGB-to-luma, it programs BT.709 or BT.2020 luma coefficients based on color space; otherwise it programs pass-through G coefficients.
- Histogram read checks the channel mask and buffer-ready status, locks the histogram, resets index, reads 256 bins per enabled channel into accumulating output arrays, unlocks, and reports whether data was available.
- Converter setup largely follows DCN4.01 setup: reset format bits, map surface format to pixel format/color-space/CSC selection, optionally program 2-bit alpha LUT, set alpha/dealpha/re-alpha state, and program post CSC with custom or default matrix.
- Construction fills the DCN4.2 base object, vtable, caps, and register metadata.

## Dependencies
- Includes `dm_services.h`, `core_types.h`, `reg_helper.h`, `dcn42_dpp.h`, and `dcn35/dcn35_dpp.h`.
- Reuses `dpp401_dscl_set_scaler_manual_scale`, `dpp401_set_cursor_attributes`, `dpp401_set_cursor_position`, `dpp401_set_optional_cursor_attributes`, `dpp401_set_cursor_matrix`, `dpp35_dppclk_control`, `dpp35_program_bias_and_scale_fcnv`, and DCN3 color helpers.
- Depends on DCN4.2 histogram register fields and `struct cm_hist_control`/`struct cm_hist`.

## Integration Points
- Resource construction for DCN4.2 calls `dpp42_construct`.
- Histogram hooks integrate with generic DPP CM histogram collection through `.dpp_cm_hist_control` and `.dpp_cm_hist_read`.
- Scaler and cursor integration remains through DCN4.01 APIs, so DCN4.2 behavior inherits their cache and programming risks.

## Risks
- Histogram read accumulates into `hist_out` rather than clearing it, so callers must initialize or intentionally accumulate.
- Histogram readiness combines buffer A/B status with logical OR and then drains the same data register sequence; hardware semantics must match this use.
- DCN4.2 setup bypasses post CSC only for no adjustment unless format selection demands ICSC; it differs slightly from DCN3 bypass helper use.
- Reusing DCN4.01 scaler/cursor functions requires the DCN4.2 register structure prefix and field names to stay compatible with expected accesses.

## Test and Build Signals
- Build validates DCN4.2 register fields, histogram hooks in `struct dpp_funcs`, and compatibility with reused DCN4.01/DCN3.5 functions.
- Runtime validation should cover histogram configuration/read for RGB, BT.2020 RGB, enabled channel masks, unavailable buffers, and initialized output arrays.
- Display tests should also cover DCN4.2 format setup, split alpha LUT registers, scaler reuse, and cursor reuse.

# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dpp/dcn10/dcn10_dpp_dscl.c

## Purpose

This file implements DCN10 DPP scaler (DSCL) and line-buffer programming. It chooses scaler modes, powers DSCL memory, configures the line buffer, loads scaler filter coefficients, computes line-buffer partition counts, writes manual ratios and initial phases, and programs the active output rectangle.

The main entry point is `dpp1_dscl_set_scaler_manual_scale()`, which turns a prepared `struct scaler_data` into register programming for manual scaling mode.

## Important APIs and Data Structures

- `dpp1_dscl_set_scaler_manual_scale()` is the primary exported scaler programming API.
- `dpp1_dscl_calc_lb_num_partitions()` computes Y and chroma line-buffer partition capacity for a selected `enum lb_memory_config`.
- `dpp1_dscl_is_lb_conf_valid()` validates whether the partition count can support a vertical ratio and tap count.
- `dpp1_dscl_get_dscl_mode()` maps pixel format and scale ratios into `enum dscl_mode_sel`.
- `dpp1_power_on_dscl()` controls DSCL LUT memory power and optionally defers low-power disable writes.
- `dpp1_dscl_set_lb()` writes line-buffer data format and memory configuration.
- `dpp1_dscl_set_scl_filter()` chooses coefficient tables and swaps coefficient RAM when filter pointers change.
- `dpp1_dscl_set_manual_ratio_init()` writes horizontal, vertical, luma, chroma, and bottom-field ratios and initial phases.
- `struct scaler_data` supplies format, ratios, taps, viewport, recout, active size, line-buffer params, sharpness, and initial phases.
- `struct line_buffer_params`, `enum lb_memory_config`, `enum lb_pixel_depth`, and `enum dc_pixel_format` drive memory and data-format decisions.

## Control Flow

Manual scaler programming flow:

1. Compute the desired DSCL mode from processing caps, ratios, pixel format, and debug `always_scale`.
2. Return early if the cached `dpp->scl_data` matches the requested data.
3. Power on DSCL memory when low-power DSCL management is enabled and scaling is not bypassed.
4. Disable AutoCal and boundary mode.
5. Program `RECOUT_START`, `RECOUT_SIZE`, and `MPC_SIZE`.
6. Write `SCL_MODE.DSCL_MODE`.
7. If the DSCL is fully bypassed, optionally power it back down and return.
8. Select the first valid line-buffer configuration with enough partitions for luma and chroma vertical taps.
9. Program line-buffer format and memory partition fields.
10. Return early for 444 bypass mode after line-buffer setup.
11. Program black offsets for RGB or YCbCr.
12. Program manual scale ratios and initial phases.
13. Program luma and chroma tap counts.
14. Load or reuse scaler filters and swap coefficient RAM if needed.

Filter loading flow:

1. Detect 2-tap hardware coefficient cases and optional sharpness.
2. For non-hardcoded filters, map tap count and ratio to a 64-phase coefficient table.
3. Compare selected filter pointers against cached filter pointers.
4. If anything changed, write coefficient RAM phase and tap-pair data for luma and, when needed, chroma.
5. Toggle `SCL_COEF_RAM_SELECT` and set chroma coefficient mode.

Line-buffer selection flow:

1. Try `LB_MEMORY_CONFIG_1`.
2. Try `LB_MEMORY_CONFIG_2`.
3. For 420 formats, try `LB_MEMORY_CONFIG_3`.
4. Fall back to `LB_MEMORY_CONFIG_0` and assert that it is valid.
5. Debug `use_max_lb` bypasses this search and selects a max configuration.

## Dependencies

- Includes `dm_services.h`, `core_types.h`, `reg_helper.h`, `dcn10/dcn10_dpp.h`, and `basics/conversion.h`.
- Uses fixed-point helpers such as `dc_fixpt_u3d19()`, `dc_fixpt_u0d19()`, `dc_fixpt_floor()`, `dc_fixpt_ceil()`, and `dc_fixpt_add()`.
- Uses scaler coefficient providers `get_filter_8tap_64p()` through `get_filter_2tap_64p()`.
- Uses register helpers `REG_SET`, `REG_SET_2`, `REG_SET_3`, `REG_SET_4`, `REG_UPDATE`, `REG_READ`, `REG_WAIT`, and field extraction helper `get_reg_field_value_ex()`.
- Reads debug knobs under `dpp_base->ctx->dc->debug`, including `always_scale`, `use_max_lb`, and `enable_mem_low_power.bits.dscl`.

## Integration Points

- Declared APIs live in `dcn10_dpp.h`.
- `dcn20_dpp.c` installs `dpp1_dscl_set_scaler_manual_scale()` and `dpp1_get_optimal_number_of_taps()` in the DCN20 function table, while replacing the line-buffer partition callback with `dscl2_calc_lb_num_partitions()`.
- `dcn201_dpp.c` also reuses this scaler entry point and supplies its own tap-selection function.
- The scaler path uses `dpp->base.caps->dscl_calc_lb_num_partitions`, allowing later generations to reuse this programming flow with generation-specific memory sizing.

## Risks

- The scaler cache uses a full `memcmp()` of `struct scaler_data`. Padding bytes or non-semantic fields can cause unnecessary programming or hide intended changes if callers leave stale data.
- Line-buffer validity depends on integer ceilings of fixed-point ratios and tap counts. Boundary cases near exact integer ratios or ratio 8 are sensitive.
- The coefficient cache compares filter pointers, not filter contents. This is fine for static coefficient tables but risky if future providers return mutable buffers.
- The code writes `taps - 1` into hardware fields. Invalid zero taps from callers would underflow.
- DSCL power-down may be deferred through `deferred_reg_writes`; callers must later flush deferred writes for low-power state to take effect.
- Chroma coefficient mode is tied to YCbCr/video format detection. Misclassified formats can leave chroma filters unprogrammed or unnecessarily enabled.

## Test and Build Signals

- Compile coverage should validate all DSCL, SCL, LB, RECOUT, MPC, and AutoCal register fields in the field tables.
- Scaler tests should cover identity ratios, forced scaling, RGB scaling, YCbCr 444, 420 luma/chroma bypass cases, FP16 fixed-format bypass, and DSCL bypass.
- Partition tests should cover all `LB_MEMORY_CONFIG_*` branches, alpha-enabled lines, zero-width guard paths, and max partition clamping to 64.
- Register-mock tests should assert coefficient RAM is written only when filters change and that RAM select toggles on updates.
- Low-power tests should cover both immediate `LUT_MEM_PWR_FORCE` writes and deferred DSCL disable behavior.

# Research: sources/linux/drivers/gpu/drm/amd/display/dc/sspl/dc_spl_scl_easf_filters.c

## Purpose

This file provides the table-driven EASF scaler filter coefficient selection and EASF register lookup helpers for the AMD display SPL scaler path. It owns static coefficient tables for 64-phase 3-tap, 4-tap, and 6-tap EASF filters, plus helper APIs that select the correct coefficient table or register value from tap count and fixed-point scale ratio inputs.

## Important APIs/Data Structures

- `easf_filter_*_64p_ratio_*` arrays hold 64-phase coefficient tables for 3, 4, and 6 taps at ratio buckets from 0.30 through 1.00.
- Separate coefficient families exist for the default output format and the `_s1_12` tables, while `spl_dscl_get_easf_filter_coeffs_64p_s1_10()` exposes the s1.10 coefficient variant.
- `struct scale_ratio_to_reg_value_lookup` entries map ratio thresholds, expressed as numerator and denominator pairs, to packed hardware register values.
- Lookup tables such as `easf_v_bf3_mode_lookup`, `easf_h_bf3_mode_lookup`, `easf_reducer_gain*_lookup`, `easf_gain_ring*_lookup`, and 3-tap tilt tables supply EASF tuning register values.
- Public APIs include `spl_set_filters_data()`, EASF coefficient getters, BF mode getters, reducer/gain ring getters, and 3-tap ring-estimator tuning getters.

## Control Flow

- The static `spl_get_easf_filter_{3,4,6}tap_64p()` helpers compare `ratio.value` against fixed-point thresholds `3/10` through `9/10` and return the first matching coefficient bucket, falling back to the 1.00 bucket.
- `spl_dscl_get_easf_filter_coeffs_64p()` dispatches only tap counts 3, 4, and 6. Any other tap count triggers `SPL_BREAK_TO_DEBUGGER()` and returns `NULL`.
- The `_s1_10` path mirrors the main selector but returns the non-`_s1_12` tables through `spl_dscl_get_easf_filter_coeffs_64p_s1_10()`.
- `spl_set_filters_data()` chooses EASF filters per direction when `enable_easf_h` or `enable_easf_v` is true. EASF uses reciprocal ratios, while the legacy scaler filter path uses normal input/output ratios.
- `spl_easf_get_scale_ratio_to_reg_value()` initializes the result to the last table entry, scans thresholds in order, stops on a negative sentinel, and returns the threshold register value when `ratio` is below that threshold.
- The public EASF tuning getters choose a 4-tap or 6-tap lookup table where applicable, return 0 for unsupported tap counts, and delegate threshold scanning to the generic lookup helper.

## Dependencies

- Includes `spl_debug.h` for `SPL_BREAK_TO_DEBUGGER()` and assertion behavior.
- Includes `dc_spl_filters.h` and `dc_spl_scl_filters.h` to interoperate with the non-EASF scaler filter path.
- Includes `dc_spl_scl_easf_filters.h` for public prototypes and `struct scale_ratio_to_reg_value_lookup`.
- Depends on `dc_spl_types.h` structures such as `struct dscl_prog_data`, `struct spl_scaler_data`, `struct spl_taps`, and `struct spl_ratios`.
- Uses fixed-point helpers and constants from `spl_fixpt31_32.h`, especially `spl_fixpt_from_fraction()` and raw `struct spl_fixed31_32.value` comparisons.

## Integration Points

- `spl_set_filters_data()` is the main integration point with scaler programming data. It populates `dscl_prog_data->filter_h`, `filter_v`, `filter_h_c`, and `filter_v_c`.
- The EASF tuning getters provide register-ready values for fields in `struct dscl_prog_data`, including BF3 modes, reducer gains, gain ring values, and 3-tap tilt controls.
- Non-EASF filter selection is intentionally kept in the same control path by calling `spl_dscl_get_filter_coeffs_64p()` when EASF is disabled per direction.
- The coefficient pointers returned here are raw static table addresses intended to be consumed by downstream DSCL register programming code.

## Risks

- Unsupported EASF tap counts are treated as programmer errors in coefficient getters. A caller that passes 1, 2, 5, 7, or 8 taps into the EASF coefficient API gets a debugger break and `NULL`.
- EASF and non-EASF use opposite ratio conventions in `spl_set_filters_data()`. Confusing `ratios` with `recip_ratios` would select the wrong coefficient bucket.
- Lookup tables rely on ordered thresholds and negative sentinel entries. Reordering or removing sentinels can silently change fallback register values.
- The file returns pointers to static arrays without length metadata, so callers must infer table length from tap count and 64-phase layout.
- Register values are opaque packed constants. There is no local validation that values match a specific hardware generation's field layout.

## Test/Build Signals

- Build signal: this file must compile with the SSPL objects and resolve both EASF and base scaler filter prototypes.
- Static review signal: coefficient table sizes should match tap count times the 33 stored phase rows used by these tables, for example 99 entries for 3 taps, 132 for 4 taps, and 198 for 6 taps.
- Behavioral signal: unit or integration tests should exercise ratios below 0.30, at each 0.10 threshold boundary, and above 0.90 for 3-, 4-, and 6-tap paths.
- Regression signal: tests should verify that EASF-enabled filter selection uses reciprocal ratios while disabled selection uses normal ratios.
- Error-path signal: invalid tap counts should be covered by debug builds because the public coefficient getter intentionally breaks on impossible inputs.

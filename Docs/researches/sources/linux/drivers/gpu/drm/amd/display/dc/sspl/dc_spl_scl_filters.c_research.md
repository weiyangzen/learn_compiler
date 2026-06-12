# Research: sources/linux/drivers/gpu/drm/amd/display/dc/sspl/dc_spl_scl_filters.c

## Purpose

This file supplies the legacy DSCL 64-phase scaler coefficient tables and tap/ratio selection logic for the AMD display SPL scaler path. It covers 2-tap through 8-tap filters and returns the static coefficient table that best matches the requested tap count and scale ratio.

## Important APIs/Data Structures

- `filter_2tap_64p` is the dedicated 2-tap coefficient table.
- `filter_{3,4,5,6,7,8}tap_64p_upscale` handle ratios below 1.0.
- `filter_{3,4,5,6,7,8}tap_64p_116`, `_149`, and `_183` provide downscale buckets for ratios below 4/3, below 5/3, and above or equal to 5/3.
- Static helpers `spl_get_filter_{2,3,4,5,6,7,8}tap_64p()` select a table for each tap count.
- Public API `spl_dscl_get_filter_coeffs_64p()` dispatches by tap count and returns a `const uint16_t *` coefficient pointer.

## Control Flow

- The public getter checks tap count from 8 down to 1 and delegates to a tap-specific helper.
- For taps 3 through 8, the helper first selects the upscale table when `ratio < 1.0`.
- For downscale ratios, the helper selects `_116` when `ratio < 4/3`, `_149` when `ratio < 5/3`, and `_183` otherwise.
- Tap count 2 always returns the fixed 2-tap table, independent of ratio.
- Tap count 1 returns `NULL`, representing bypass or no filter coefficients.
- Any tap count outside 1 through 8 triggers `SPL_BREAK_TO_DEBUGGER()` and returns `NULL`.

## Dependencies

- Includes `spl_debug.h` for debug break behavior on impossible tap counts.
- Includes `dc_spl_scl_filters.h`, which provides the public prototype and pulls in `dc_spl_types.h`.
- Uses `struct spl_fixed31_32`, `spl_fixpt_one`, and `spl_fixpt_from_fraction()` from the SSPL fixed-point API.
- Uses `SPL_NAMESPACE()` so the symbol can be optionally namespaced by the build.

## Integration Points

- The primary consumer is the scaler programming path that needs coefficient memory for DSCL filter programming.
- `dc_spl_scl_easf_filters.c` calls `spl_dscl_get_filter_coeffs_64p()` from `spl_set_filters_data()` when EASF is disabled horizontally or vertically.
- Returned pointers populate `struct dscl_prog_data` filter fields such as `filter_h`, `filter_v`, `filter_h_c`, and `filter_v_c`.
- Ratio inputs are the normal scaler ratios, unlike the EASF path that uses reciprocal ratios for its coefficient selection.

## Risks

- Ratio thresholds are hard-coded bucket boundaries. Visual quality changes can result from small edits to `4/3`, `5/3`, or the ratio convention at call sites.
- Tap count 1 returning `NULL` is an expected condition, while other invalid tap counts also return `NULL` after a debug break. Callers must distinguish intended bypass from bad input by their own tap validation.
- The coefficient arrays have no explicit metadata tying tap count to array length; consumers must know the 64-phase layout used by the hardware.
- Coefficients include signed fixed-point values encoded in `uint16_t`; treating them as unsigned arithmetic values outside the hardware programming context would be incorrect.
- Table corruption is hard to detect at compile time because values are opaque hardware coefficients.

## Test/Build Signals

- Build signal: successful compilation verifies all coefficient arrays and fixed-point helper references resolve.
- Static signal: array lengths should remain consistent with tap count, with 66 entries for 2 taps and 33 rows times tap count for 3 through 8 taps.
- Behavioral signal: tests should exercise tap counts 1 through 8 and ratio buckets below 1.0, between 1.0 and 4/3, between 4/3 and 5/3, and at or above 5/3.
- Integration signal: EASF-disabled paths in `spl_set_filters_data()` should return the same pointers as direct calls to this file's public getter with the scaler's normal ratios.
- Error signal: invalid tap counts should trigger debug assertions in debug-capable builds.

# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_scl_filters.c

## Purpose
`dce_scl_filters.c` provides scaler filter coefficient tables for DCE transform/scaler programming. It stores fixed Lanczos-style coefficients for different tap counts, phase counts, and scale-ratio bands, then exposes selector functions that return the coefficient table appropriate for a requested scaling ratio.

## Important APIs/Data Structures
- Static coefficient arrays include 2-tap 16-phase, 2-tap 64-phase, 3/4-tap 16-phase tables, and 3 through 8-tap 64-phase tables.
- Ratio bands are represented by table suffixes: `_upscale`, `_116`, `_149`, and `_183`.
- Public selectors: `get_filter_3tap_16p()`, `get_filter_3tap_64p()`, `get_filter_4tap_16p()`, `get_filter_4tap_64p()`, `get_filter_5tap_64p()`, `get_filter_6tap_64p()`, `get_filter_7tap_64p()`, `get_filter_8tap_64p()`, `get_filter_2tap_16p()`, and `get_filter_2tap_64p()`.
- Selectors use `struct fixed31_32`, `dc_fixpt_one`, and `dc_fixpt_from_fraction()` from the transform/fixed-point support included through `transform.h`.

## Control Flow
There is no mutable runtime state. Each ratio-based selector compares `ratio.value` to fixed thresholds: less than 1.0 selects the upscale table, less than 4/3 selects the 1.16 table, less than 5/3 selects the 1.49 table, and larger ratios select the 1.83 table. The 2-tap selectors always return the single fixed table for their phase count.

## Dependencies
- Includes `transform.h`, which provides fixed-point types/constants and the declarations expected by scaler programming code.
- Coefficient arrays are `uint16_t` tables in hardware coefficient encoding documented in comments as quantized/output formats such as s1.10 and s1.12.
- Consumers must know each table's length from tap and phase count; the functions return only pointers.

## Integration Points
- DCE transform/scaler code calls these selectors when loading horizontal or vertical filter coefficients.
- The arrays are grouped by tap count and phase count to match scaler hardware programming modes.
- Fixed-point ratio thresholds must match the scaler's interpretation of input/output scale ratio.

## Risks
- The functions return raw pointers without length metadata, so caller tap/phase selection must match the chosen accessor.
- Coefficient tables are large constants; accidental edits can produce subtle image quality issues instead of compile failures.
- Boundary behavior is strict `<`: exact 1.0 ratio selects the `_116` table, exact 4/3 selects `_149`, and exact 5/3 selects `_183`.
- The visible file contains long literal arrays and no static assertions for expected table sizes.

## Test/Build Signals
- Build signal is successful compilation and linkage of all selector functions expected by transform/scaler code.
- Runtime/image-quality signals include scaler coefficient load success, absence of underrun/asserts in transform programming, and visual validation for upscale and downscale ratios around 1.0, 4/3, and 5/3 thresholds.
- Unit-style validation could verify that each returned pointer corresponds to the expected ratio band and tap/phase table.

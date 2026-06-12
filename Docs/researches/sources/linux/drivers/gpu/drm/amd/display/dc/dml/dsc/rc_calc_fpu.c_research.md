# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dsc/rc_calc_fpu.c

## Purpose
This file calculates DSC rate-control parameters using floating-point arithmetic. It selects QP min/max tables, derives range offsets, computes initial fullness/transmit delay and line BPG offsets, applies DSC minor-version adjustments, and fills fixed RC model fields.

## Important APIs/Data Structures
- `_do_calc_rc_params()` is the exported implementation. It fills `struct rc_params` for a color mode, bit depth, DRM bpp value, native 422/420 flag, slice geometry, and DSC minor version.
- `get_qp_set()` selects one of the static QP tables from `qp_tables.h` based on mode, bpc, min/max selector, and bpp.
- `get_ofs_set()` fills the 15-entry offset set from piecewise formulas based on color mode and bpp.
- `median3()` and `dsc_roundf()` support clamp-like offset and rounding formulas.
- Macros `table_hash`, `MODE_SELECT`, and `TABLE_CASE` implement compact table selection and mode-specific arithmetic.

## Control Flow
1. `_do_calc_rc_params()` calls `dc_assert_fp_enabled()` to verify FPU access is allowed in the kernel context.
2. It converts DRM bpp from sixteenths to float bpp and halves it for native 422/420 modes.
3. It sets quantization increment limits and computes `bpp_group`, initial fullness offset, first/second line BPG offsets, and initial transmit delay based on color mode.
4. It adjusts slice width for 422/420, handles padding-related transmit delay correction, and fills flatness QP thresholds.
5. It calls `get_qp_set()` for min and max QP sets, optionally decrements QPs for DSC 1.1 444 mode, then calls `get_ofs_set()`.
6. It writes fixed RC model size, edge factor, target offsets, and the 14 RC buffer thresholds.

## Dependencies
- Includes `rc_calc_fpu.h` for public types and declaration.
- Includes `qp_tables.h` for the static lookup tables.
- Includes `amdgpu_dm/dc_fpu.h` for `dc_assert_fp_enabled()`.
- Uses kernel/common helpers such as `swap`, `min`, `memcpy`, and `dm_error` through included environment headers.
- Uses DRM DSC bpp convention via `u16 drm_bpp` from `<drm/display/drm_dsc.h>` included by the header.

## Integration Points
- Called by DSC configuration code that needs to populate RC parameters for DSC PPS/programming.
- Consumes static QP tables from `qp_tables.h` and writes the `struct rc_params` defined in `rc_calc_fpu.h`.
- Must run only in an FPU-enabled DC context.

## Risks
- `get_qp_set()` computes the table index by `(bpp - first_bpp) * 2` and assumes exact half-step bpp alignment. Non-table bpp values can truncate to an unintended row.
- If requested bpp is above a table, the function logs an error but does not initialize the destination QP set.
- There is no explicit lower-bound check for bpp below `table[0].bpp`; a negative index would read before the table.
- The exported parameter name has a typo, `is_navite_422_or_420`, which callers must match.
- Floating-point use in kernel code requires correct FPU guard context; calling without it can violate kernel FPU rules.
- The piecewise formulas are dense and hard to audit; small changes can alter DSC stream quality or compliance.

## Test/Build Signals
- Build coverage checks table names, enum values, and RC parameter structure alignment.
- Runtime should assert FPU availability through `dc_assert_fp_enabled()`.
- Focused tests should cover all color modes, 8/10/12 bpc, DSC minor versions 1.1 and later, native 422/420 bpp halving, slice widths not divisible by 3, and bpp values at table lower/upper boundaries.
- Golden comparisons against known DSC RC parameter sets are the strongest signal.

# Research: sources/linux/drivers/staging/media/atomisp/pci/sh_css_param_dvs.c

## Purpose
`sh_css_param_dvs.c` allocates, initializes, copies, and frees DVS 6-axis coordinate tables, and dispatches DVS/DVS2 statistics conversion from ISP format to host format.

## Important APIs/Data Structures
Public functions are `generate_dvs_6axis_table()`, `generate_dvs_6axis_table_from_config()`, `free_dvs_6axis_table()`, `copy_dvs_6axis_table()`, and `ia_css_dvs_statistics_get()`. Internal helpers allocate a `struct ia_css_dvs_6axis_config` and its Y/UV coordinate arrays, initialize default coordinates from frame resolution and DVS offset, or copy coordinates from an existing config.

## Control Flow
Allocation chooses table dimensions from either a source config or frame resolution macros, allocates four coordinate arrays, and unwinds through `free_dvs_6axis_table()` on any failure. Default initialization fills Y and UV X/Y arrays with block-position coordinates shifted by `DVS_COORD_FRAC_BITS`, using half offsets for UV. Copy paths assert matching dimensions before `memcpy()`. Statistics dispatch calls the DVS or DVS2 decoder based on `enum dvs_statistics_type`.

## Dependencies
The file includes DVS parameter definitions, assert/type support, CSS error/types, and debug logging. It depends on allocation helpers, `DVS_TABLE_IN_BLOCKDIM_*`, `DVS_BLOCKDIM_*`, `DVS_COORD_FRAC_BITS`, and decoder functions `ia_css_get_dvs_statistics()` and `ia_css_get_dvs2_statistics()`.

## Integration Points
`sh_css_params.c` uses these APIs to create default DVS 6-axis tables for binaries with DVS support, copy per-pipe DVS configs, and free DVS tables during parameter invalidation/uninit. Host statistics APIs use `ia_css_dvs_statistics_get()` to translate firmware output.

## Risks
Dimension and pointer validity are mostly enforced by assertions, which may not protect production builds if assertions are disabled. Comments assume YUV 4:2:0 UV sizing, so other formats require care. Allocation multiplies dimensions without explicit overflow checks.

## Test/Build Signals
Runtime signals include successful DVS table allocation for representative frame sizes, correct default coordinate values, copying between same-sized configs, failure unwinding, and statistics conversion for both DVS and DVS2 types. Build signals require DVS macros and decoder functions.

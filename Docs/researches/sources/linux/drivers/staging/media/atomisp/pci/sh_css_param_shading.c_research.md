# Research: sources/linux/drivers/staging/media/atomisp/pci/sh_css_param_shading.c

## Purpose
`sh_css_param_shading.c` prepares lens-shading correction tables for ISP consumption by generating identity tables, cropping and interpolating sensor tables to binary-specific grids, and allocating/freeing shading-table storage.

## Important APIs/Data Structures
Public functions are `sh_css_params_shading_id_table_generate()`, `prepare_shading_table()`, `ia_css_shading_table_alloc()`, and `ia_css_shading_table_free()`. The key data structure is `struct ia_css_shading_table`, with per-color `data[]`, width/height, sensor dimensions, and fraction-bit metadata.

## Control Flow
`crop_and_interpolate()` performs bilinear interpolation per color plane while accounting for left/right/top padding, sensor binning, and table/grid cell sizes. `prepare_shading_table()` either generates an identity table when no input is supplied or computes binary input dimensions, BDS-scaled padding/cropping, clips to sensor dimensions, allocates an output table, and interpolates every color plane. Allocation creates one data plane per shading color and unwinds partial allocations on failure; free releases each plane then the table.

## Dependencies
The file includes Linux math/slab, math support, shading and binary APIs, assertions, CSS defs/internal/debug, pipe binary descriptions, HRT, and platform support. It uses `IA_CSS_SC_NUM_COLORS`, `ISP_VEC_NELEMS`, BDS fraction helpers, and binary fields such as `sctbl_width_per_color`, `sctbl_height`, padding, cropping, and DVS envelope.

## Integration Points
`sh_css_params.c` calls these functions when SC parameters change and when returning the current shading table. The generated/interpolated table is converted to ISP DDR layout by parameter storage code.

## Risks
Interpolation math is complex and depends on nonzero table dimensions because it divides by `width - 1` and `height - 1`. Padding calculations use signed and unsigned values together, so underflow/overflow mistakes are possible. Identity tables set all values to one with zero fraction bits, which must match ISP expectations.

## Test/Build Signals
Runtime validation should cover no input table, full-resolution input, sensor binning, BDS factors, left/top cropping, padding edge cases, and allocation failures. Build signals require binary descriptor fields and shading table type definitions.

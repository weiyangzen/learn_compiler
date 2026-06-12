# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dwb/dcn30/dcn30_cm_common.h

## Purpose
This header defines DCN3 transfer-function register metadata shared by DWB output gamma programming and declares color-management helper routines.

## Important APIs/Data Structures
It extends `TF_HELPER_REG_FIELD_LIST` with `field_region_start_base` and `field_offset`, defines `struct DCN3_xfer_func_shift`, `struct DCN3_xfer_func_mask`, and `struct dcn3_xfer_func_reg`, and declares `cm_helper_program_gamcor_xfer_func`, `cm3_helper_translate_curve_to_hw_format`, `cm3_helper_convert_to_custom_float`, and `is_rgb_equal`.

## Control Flow
There is no local execution. DWB CM code fills a `dcn3_xfer_func_reg` with register addresses plus masks/shifts, then passes it to common CM helpers for LUT/region programming.

## Dependencies
It depends on `dcn10/dcn10_cm_common.h` for the base transfer-function helper field and register macros and for shared color-management data types such as `pwl_params`.

## Integration Points
`dcn30_dwb_cm.c` uses this header to program OGAM RAM A/B and translate transfer functions into hardware PWL data.

## Risks
The register metadata structure must match helper expectations. Incorrect shifts or register addresses can corrupt LUT programming even when the translation math is correct.

## Test/Build Signals
Compilation validates base CM helper compatibility. Runtime tests should cover OGAM bypass, RAM A/B alternation, equal-RGB fast path, and custom transfer functions translated through the declared helpers.

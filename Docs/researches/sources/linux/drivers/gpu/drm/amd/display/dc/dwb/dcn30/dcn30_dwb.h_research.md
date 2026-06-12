# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dwb/dcn30/dcn30_dwb.h

## Purpose
This header defines the DCN3.0 DWB register block model, field-mask lists, object structure, and exported writeback/color-management operations.

## Important APIs/Data Structures
Important items are `TO_DCN30_DWBC`, `DWBC_COMMON_REG_LIST_DCN30`, `DWBC_COMMON_MASK_SH_LIST_DCN30`, `DWBC_REG_FIELD_LIST_DCN3_0`, `struct dcn30_dwbc_registers`, `enum dwbscl_coef_filter_type_sel`, `struct dcn30_dwbc_mask`, `struct dcn30_dwbc_shift`, and `struct dcn30_dwbc`. It also declares DWB frame-capture, denorm, HDR multiplier, gamut remap, and OGAM APIs.

## Control Flow
There is no runtime flow. The macros generate ASIC-specific register, shift, and mask tables. `dcn30_dwbc_construct` consumes those tables to create a `struct dwbc` implementation.

## Dependencies
It relies on AMD display register macro conventions and on `dwb.h`/resource declarations included by implementation files.

## Integration Points
`dcn30_dwb.c` and `dcn30_dwb_cm.c` use this header for register access. DCN35 extends its field list with one FGCg field and reuses the object layout.

## Risks
The field list is very large and covers DWB_TOP, DWBSCL, and DWBCP. Any mismatch between register list, shift list, and implementation field names breaks hardware programming. Adding scaler support would require careful use of currently declared DWBSCL fields.

## Test/Build Signals
Build catches missing generated fields. Runtime signals are successful DWB construction, frame-capture programming, OGAM/gamut writes, and no invalid field accesses on ASIC-specific register tables.

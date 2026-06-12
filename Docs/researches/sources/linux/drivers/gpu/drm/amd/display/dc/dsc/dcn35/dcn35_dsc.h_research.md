# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dsc/dcn35/dcn35_dsc.h

## Purpose
This header extends the DCN20 DSC register field model for DCN3.5 by adding the `DSC_FGCG_REP_DIS` field used to control fine-grain clock gating.

## Important APIs/Data Structures
It defines `DSC_REG_LIST_SH_MASK_DCN35`, `DSC_FIELD_LIST_DCN35`, `struct dcn35_dsc_shift`, `struct dcn35_dsc_mask`, and prototypes for `dsc35_construct` and `dsc35_set_fgcg`.

## Control Flow
There is no executable flow. The wrapper field-list macro embeds the full DCN20 field list inside an anonymous struct and appends the DCN35-only FGCg field, allowing `dcn35_dsc.c` to cast the tables back to DCN20-compatible pointers for shared helper code.

## Dependencies
It depends directly on `dcn20/dcn20_dsc.h` for the base register lists, base object type, and shared DSC declarations.

## Integration Points
ASIC resource files use these macros when building register shift/mask tables for DCN35 DSC blocks. The construct function still accepts a `struct dcn20_dsc`, so generic DCN20 helper code remains the backend implementation.

## Risks
Anonymous-struct layout compatibility is central here. If the base field list changes or the DCN35 field wrapper is initialized incorrectly, register accesses can target wrong fields while still compiling.

## Test/Build Signals
Compilation validates that generated DCN35 register headers provide `DSC_FGCG_REP_DIS`. Runtime signals include successful DSC programming using inherited DCN20 paths and correct FGCg disable/enable writes.

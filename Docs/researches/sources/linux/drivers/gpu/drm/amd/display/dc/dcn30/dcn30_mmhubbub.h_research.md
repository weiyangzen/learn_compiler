# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dcn30/dcn30_mmhubbub.h

## Purpose
This header defines DCN3 MMHUBBUB/MCIF writeback register lists, masks, fields, wrapper type, and constructor.

## Important APIs/Data Structures
Macros include `TO_DCN30_MMHUBBUB`, `MCIF_WB_COMMON_REG_LIST_DCN3_0`, `MCIF_WB_COMMON_REG_LIST_DCN30`, `MCIF_WB_COMMON_MASK_SH_LIST_DCN3_0`, `MCIF_WB_COMMON_MASK_SH_LIST_DCN30`, `MCIF_WB_REG_FIELD_LIST_DCN3_0`, and `MCIF_WB_REG_VARIABLE_LIST_DCN3_0`. Structures are `dcn30_mmhubbub_registers`, `dcn30_mmhubbub_mask`, `dcn30_mmhubbub_shift`, and `dcn30_mmhubbub`. The constructor is `dcn30_mmhubbub_construct()`.

## Control Flow
There is no executable flow. The macro lists support two register naming styles and extend DCN20 MCIF fields with warmup and DRAM speed-change fields.

## Dependencies
It includes `dcn20/dcn20_mmhubbub.h` and relies on DCN20 MCIF field-list macros, generic `mcif_wb`, and ASIC register symbols at expansion sites.

## Integration Points
`dcn30_mmhubbub.c` uses these descriptors to implement warmup, buffer configuration, and arbitration. Resource code instantiates per-writeback MCIF tables with these macros.

## Risks
Two similar register-list/mask-list variants can be confused by resource code. Some fields, such as `MMHUBBUB_WARMUP_P_VMID`, are present in one list but not the other. Because many fields are inherited from DCN20, DCN3-specific register drift must be explicitly represented.

## Test/Build Signals
Compilation of resource table initializers validates macro compatibility. Runtime tests should confirm address, pitch, watermark, warmup, interrupt, and status fields map to the expected hardware registers.

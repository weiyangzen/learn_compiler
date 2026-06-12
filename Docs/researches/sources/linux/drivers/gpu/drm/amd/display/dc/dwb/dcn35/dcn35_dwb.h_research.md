# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dwb/dcn35/dcn35_dwb.h

## Purpose
This header extends the DCN30 DWB register field model for DCN3.5 by adding the DWB fine-grain clock-gating repeat-disable field.

## Important APIs/Data Structures
It defines `DWBC_COMMON_MASK_SH_LIST_DCN35`, `DWBC_REG_FIELD_LIST_DCN3_5`, `struct dcn35_dwbc_mask`, `struct dcn35_dwbc_shift`, and prototypes for `dcn35_dwbc_construct` and `dcn35_dwbc_set_fgcg`.

## Control Flow
There is no runtime logic. The macro wrapper embeds `DWBC_REG_FIELD_LIST_DCN3_0` and appends `DWB_FGCG_REP_DIS`, preserving compatibility with DCN30 helper code.

## Dependencies
It includes `resource.h`, `dwb.h`, and `dcn30/dcn30_dwb.h`. It relies on the same generated register field macro conventions as DCN30.

## Integration Points
DCN35 DWB construction uses these shift/mask tables while reusing `struct dcn30_dwbc` and the DCN30 function table.

## Risks
Field layout compatibility is critical. Any change to the base DCN30 field list or the wrapper struct layout must be reflected in casts used by `dcn35_dwb.c`.

## Test/Build Signals
Compile DCN35 register-table generation and test inherited DWB operations plus FGCg toggling.

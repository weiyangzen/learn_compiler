# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dwb/dcn35/dcn35_dwb.c

## Purpose
This file adapts the DCN3.0 DWB implementation for DCN3.5 and adds fine-grain clock-gating control.

## Important APIs/Data Structures
It exports `dcn35_dwbc_construct` and `dcn35_dwbc_set_fgcg`. It operates on `struct dcn30_dwbc` while using DCN35 shift/mask structures declared in `dcn35_dwb.h`.

## Control Flow
Construction delegates to `dcn30_dwbc_construct`, casting DCN35 shift/mask tables to the DCN30 base layout. FGCg control writes `DWB_FGCG_REP_DIS` in `DWB_ENABLE_CLK_CTRL` to the inverse of the requested enable value.

## Dependencies
It depends on `reg_helper` and `dcn35_dwb.h`, which itself imports the DCN30 DWB header.

## Integration Points
DCN35 resource construction can reuse all DCN30 DWB operations while gaining access to the additional clock-gating field. Power-management code can call `dcn35_dwbc_set_fgcg`.

## Risks
The cast-based reuse depends on DCN35 shift/mask layout extending DCN30 without reordering base fields. FGCg polarity is inverted at the register field (`REP_DIS`), so callers must pass semantic enable/disable rather than field value.

## Test/Build Signals
Build should validate `DWB_FGCG_REP_DIS` presence. Runtime checks should cover DCN30 inherited enable/update/disable behavior on DCN35 and FGCg writes in both directions.

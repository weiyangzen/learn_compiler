# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn32/dcn32_clk_mgr_smu_msg.h

## Purpose
This header declares the DCN32-specific SMU message helpers layered on top of common DCN30 SMU communication.

## Important APIs/Data Structures
- `FCLK_PSTATE_NOTSUPPORTED` and `FCLK_PSTATE_SUPPORTED` encode FCLK switch policy sent to PMFW.
- Local fallback definitions for `DALSMC_MSG_SetCabForUclkPstate` and `DALSMC_Result_OK` support code paths before those constants are available through the common DALSMC header.
- Public functions cover FCLK p-state messaging, CAB ways for UCLK p-state, watermark transfer, PME workaround, hard-min-by-frequency, and DMCUB MCLK acknowledgement control.

## Control Flow
The header defines no executable logic. Its declarations are implemented in `dcn32_clk_mgr_smu_msg.c` and called by `dcn32_clk_mgr.c`.

## Dependencies
It includes `core_types.h` and `dcn30/dcn30_clk_mgr_smu_msg.h`, giving access to `struct clk_mgr_internal`, `PPCLK` definitions, and common SMU message helpers.

## Integration Points
The functions declared here are the DCN32-specific firmware control surface used by the clock update path for memory/FCLK policy, watermark programming, and PME. The hard-min helper complements common DCN30 hard-max and DPM-query functions.

## Risks
Duplicate/fallback constants can drift from the authoritative firmware header if not kept synchronized. Callers must pass valid PPCLK identifiers and MHz frequencies that fit the packed hard-min message format.

## Test/Build Signals
Build success validates function declarations and common SMU dependencies. Runtime validation is visible through hard-min completion, FCLK/CAB policy changes, watermark table transfer, and PME message success.

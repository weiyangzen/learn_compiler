# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn32/dalsmc.h

## Purpose
This header defines the DAL-to-SMU message IDs, response codes, hard-min status bitmasks, and FCLK switch enum used by the DCN32 clock-manager SMU message layer.

## Important APIs/Data Structures
- `DALSMC_Result_*` constants define PMFW response outcomes such as OK, failed, unknown command, prerequisite rejection, and busy rejection.
- `DALSMC_MSG_*` constants define mailbox commands for SMU versioning, table address/transfer, hard min/max frequency, DPM queries, display count, PME, FCLK switching, CAB for UCLK p-state, DMCUB wait behavior, and hard-min status.
- `CHECK_HARD_MIN_CLK_*` bitmasks identify which clock domains have completed hard-min arbitration.
- `FclkSwitchAllow_e` encodes FCLK switch disallow/allow policy.

## Control Flow
The header has no executable logic. `dcn32_clk_mgr_smu_msg.c` uses these constants to build mailbox messages and to interpret response and hard-min status registers.

## Dependencies
There are no included dependencies in this header. It provides standalone integer constants and an enum.

## Integration Points
The DCN32 SMU message wrapper uses `DALSMC_MSG_SetHardMinByFreq`, `DALSMC_MSG_ReturnHardMinStatus`, `DALSMC_MSG_SetFclkSwitchAllow`, `DALSMC_MSG_SetCabForUclkPstate`, `DALSMC_MSG_BacoAudioD3PME`, and `DALSMC_MSG_TransferTableDram2Smu`. The PMFW ABI must match these values.

## Risks
These constants are firmware ABI. Any mismatch with PMFW command numbering or bit definitions can cause commands to be ignored, misinterpreted, or reported as successful while affecting the wrong clock domain.

## Test/Build Signals
Build success confirms consumers can include the header without conflicts. Runtime signals are correct SMU command responses, completed hard-min status bits for requested clocks, successful watermark transfers, and correct FCLK/UCLK p-state behavior.

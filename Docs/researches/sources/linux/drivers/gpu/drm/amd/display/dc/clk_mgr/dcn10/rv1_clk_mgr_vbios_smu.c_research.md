# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn10/rv1_clk_mgr_vbios_smu.c

## Purpose

This file implements the Raven 1 VBIOS SMU mailbox path used by the clock manager to set DISPCLK through MP1 C2P message registers.

## Important APIs/Data Structures

- `rv1_vbios_smu_set_dispclk()` is the exported clock-manager entry point.
- `rv1_vbios_smu_send_msg_with_param()` writes the parameter and message ID registers and returns the SMU-updated parameter.
- `rv1_smu_wait_for_response()` polls the response register until the SMU leaves the busy state.
- Local `struct IP_BASE` and `MP1_BASE` define the base address translation for MP1 SMN C2P registers.
- Message/status constants define `VBIOSSMC_MSG_SetDispclkFreq` and SMU response codes.

## Control Flow

`rv1_vbios_smu_set_dispclk()` converts the requested kHz value to MHz and calls the generic send helper with the DISPCLK message ID. The send helper clears the response register, writes the argument register, triggers the message register, waits for completion, asserts success, and reads back the actual frequency. If DMCU exists and is initialized, the function also updates the PSR wait-loop count when the actual clock differs from the DFS bypass value.

## Dependencies

The file depends on `core_types.h`, `clk_mgr_internal.h`, `reg_helper.h`, `rv1_clk_mgr_vbios_smu.h`, Linux delay helpers through included infrastructure, DMCU callbacks, and `khz_to_mhz_ceil()`. It directly uses MP1 SMN C2P register addresses rather than a broader SMU API.

## Integration Points

`rv1_clk_mgr.c` installs `rv1_vbios_smu_set_dispclk` as the internal `.set_dispclk` callback. The DMCU PSR integration ensures panel self-refresh timing tracks the real DISPCLK returned by firmware.

## Risks

The polling loop has a fixed retry budget and asserts if the response is not OK, so firmware mailbox stalls can surface as assertion failures. Only DISPCLK is exported even though a DPREFCLK message ID is defined. Register address constants are embedded locally, making them sensitive to ASIC-specific MP1 layout assumptions. Return units depend on SMU returning MHz in the argument register.

## Test/Build Signals

Build coverage requires register helper macros and MP1 constants to compile. Runtime signals include successful SMU response to `SetDispclkFreq`, returned frequency at least matching display requirements, and correct PSR wait-loop behavior after DISPCLK changes.

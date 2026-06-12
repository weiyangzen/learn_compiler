# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn30/dcn30m_clk_mgr_smu_msg.c

## Purpose

This file implements the DCN30 mobile SmartMux SMU mailbox message.

## Important APIs/Data Structures

- `dcn30m_smu_set_smart_mux_switch()` sends the SmartAccess/SmartMux message and returns the response argument.
- `dcn30m_smu_send_msg_with_param()` performs the DAL mailbox transaction.
- `dcn30m_smu_wait_for_response()` polls the response register.
- It uses `DALSMC_MSG_SmartAccess` and `DALSMC_Result_OK` from `dalsmc.h`.

## Control Flow

The SmartMux function logs the requested pin state and calls the send helper with `DALSMC_MSG_SmartAccess`. The send helper waits for mailbox readiness, clears the response register, writes the argument, triggers the message, waits for completion, reports SMU timeout if needed, and reads the response argument on success.

## Dependencies

The file depends on `dcn30m_clk_mgr_smu_msg.h`, `clk_mgr_internal.h`, `reg_helper.h`, `dm_helpers.h`, `dalsmc.h`, and DC logging. It uses the fixed DAL message, argument, and response register addresses shared with DCN30.

## Integration Points

`dcn30m_clk_mgr.c` forwards the generic clock-manager SmartMux callback into this mailbox helper. PMFW interprets the SmartAccess message and pin parameter.

## Risks

This mailbox helper duplicates much of the DCN30 SMU send logic, so fixes to timeout handling or tracing can diverge. Non-OK results return false internally and leave the public response at zero, which may be ambiguous. The function assumes SmartAccess message support in firmware.

## Test/Build Signals

Build signal is successful compilation with DALSMC SmartAccess constants. Runtime signals include a non-timeout `DALSMC_Result_OK` response and expected platform behavior after changing SmartMux pins.

# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn32/dcn32_clk_mgr_smu_msg.c

## Purpose
This file implements DCN32-specific DAL-to-SMU mailbox messages for FCLK p-state permission, CAB ways for UCLK p-state, watermark table transfer, PME workaround, hard-min clock requests with optional completion polling, and DMCUB MCLK acknowledgement control.

## Important APIs/Data Structures
- `dcn32_smu_wait_for_response()` polls `DAL_RESP_REG` until nonzero and traces delay.
- `dcn32_smu_send_msg_with_param()` writes `DAL_ARG_REG`, sends `DAL_MSG_REG`, waits for `DALSMC_Result_OK`, and returns an optional output parameter.
- Delay-aware variants return aggregate wait time for hard-min status polling.
- `dcn32_smu_set_hard_min_by_freq()` packs clock type in bits 23:16 and frequency in low 16 bits, sends `DALSMC_MSG_SetHardMinByFreq`, and optionally polls `DALSMC_MSG_ReturnHardMinStatus`.
- `dcn32_smu_send_fclk_pstate_message()`, `dcn32_smu_send_cab_for_uclk_message()`, `dcn32_smu_transfer_wm_table_dram_2_smu()`, `dcn32_smu_set_pme_workaround()`, and `dcn32_smu_wait_for_dmub_ack_mclk()` are public wrappers.

## Control Flow
The send helper waits for the prior response, clears the response register, writes the argument, sends the message ID, traces it, then waits for OK. Hard-min requests send the hard-min message and, on PMFW versions that support it, repeatedly query hard-min status bits until the requested clock bit is set or roughly two seconds of accumulated wait elapse. CAB messages encode the number of ways as `(num_ways << 1) | enabled`.

## Dependencies
It depends on `dalsmc.h` for message/response IDs and status bits, `dcn32_smu13_driver_if.h` for table IDs, DCN30 SMU declarations via the header, register helpers, clock-manager internals, and DC tracing/logging.

## Integration Points
`dcn32_clk_mgr.c` uses these wrappers when updating FCLK/UCLK p-state support, memory hard-mins, watermark ranges, PME workaround, and firmware-based MCLK switching. Firmware compatibility gates for hard-min status depend on ASIC revision and SMU version.

## Risks
Hard-min completion polling can add significant latency and may time out if PMFW does not report expected bits. The DMCUB ack function sends literal message ID `0x14`, matching the DALSMC definition but less self-documenting. PMFW version thresholds are hardcoded by ASIC revision. Non-OK send responses return false without detailed recovery.

## Test/Build Signals
Build success validates DAL register and message definitions. Runtime signals include traced SMU messages/delays, completed hard-min status bits, no repeated hard-min timeouts, successful watermark transfer, and correct FCLK/UCLK p-state behavior under SubVP and MCLK-switching modes.

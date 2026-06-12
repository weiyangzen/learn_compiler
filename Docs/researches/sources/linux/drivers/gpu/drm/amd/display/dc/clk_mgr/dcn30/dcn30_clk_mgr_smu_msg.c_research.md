# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn30/dcn30_clk_mgr_smu_msg.c

## Purpose

This file implements the DCN30 DALSMC mailbox transport and typed SMU message wrappers used by the DCN3 clock manager.

## Important APIs/Data Structures

- `dcn30_smu_send_msg_with_param()` is the core mailbox transaction helper.
- `dcn30_smu_get_smu_version()`, `dcn30_smu_check_driver_if_version()`, and `dcn30_smu_check_msg_header_version()` validate firmware compatibility.
- Clock wrappers include hard min/max, DPM by index, DC-mode max DPM, min deep-sleep DCEF, display count, MALL refresh, DF cstate, and PME workaround.
- Table wrappers set high/low DRAM addresses and transfer watermark tables between SMU and DRAM.

## Control Flow

The send helper waits for the response register to become nonzero, clears it, writes the argument, writes the message ID, traces the message, waits for completion, reports timeout through `dm_helpers_smu_timeout()`, and returns success only on `DALSMC_Result_OK`. Higher-level helpers pack parameters where needed, such as clock type in bits 23:16 and MHz/DPM level in low bits, then optionally read the response argument.

## Dependencies

The file depends on `dcn30_clk_mgr_smu_msg.h`, `clk_mgr_internal.h`, `reg_helper.h`, `dm_helpers.h`, `dalsmc.h`, `dcn30_smu11_driver_if.h`, DC logging, and SMU trace/timeout macros.

## Integration Points

`dcn30_clk_mgr.c` calls these wrappers for clock hard-mins, DPM table discovery, watermark table transfer, display count, and power workarounds. The mailbox uses `DAL_MSG_REG`, `DAL_ARG_REG`, and `DAL_RESP_REG` fixed register addresses.

## Risks

No mutex or serialization is visible here, so callers must ensure SMU mailbox use is serialized by higher layers or hardware protocol. The helper ignores the readiness result before clearing response, which can mask a pre-existing bad response. Parameter packing must match PMFW exactly. Non-OK responses generally return zero/false without detailed recovery except timeout reporting.

## Test/Build Signals

Build signals are successful references to DALSMC constants and SMU11 interface types. Runtime signals include `TestMessage` returning input plus one, version checks matching `SMU11_DRIVER_IF_VERSION` and `DALSMC_VERSION`, and clock/table messages returning `DALSMC_Result_OK`.

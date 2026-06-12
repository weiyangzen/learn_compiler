# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn401/dcn401_clk_mgr_smu_msg.c

## Purpose

This file implements the DCN401 SMU message transport and typed firmware commands used by the DCN401 clock manager. It writes DAL message, argument, and response registers, validates firmware interface versions, queries DPM data, programs hard-min clocks, transfers watermark tables, and controls UCLK/FCLK pstate-related firmware features.

## Important APIs and Data Structures

- `dcn401_smu_wait_for_response()` polls `DAL_RESP_REG` until firmware writes a nonzero response.
- `dcn401_smu_send_msg_with_param()` performs a basic SMU transaction and optionally returns the argument register response.
- Delay-aware variants, `dcn401_smu_wait_for_response_delay()` and `dcn401_smu_send_msg_with_param_delay()`, aggregate wait time for hard-min status polling.
- Version/query APIs include `dcn401_smu_get_smu_version`, `dcn401_smu_check_driver_if_version`, `dcn401_smu_check_msg_header_version`, `dcn401_smu_get_dpm_freq_by_index`, `dcn401_smu_get_dc_mode_max_dpm_freq`, and `dcn401_smu_get_num_of_umc_channels`.
- Control APIs include FCLK/UCLK pstate support, CAB for UCLK pstate, DRAM address setup, watermark transfer, PME workaround, hard-min by frequency, DMUB MCLK acknowledgement behavior, DRR status, idle/active/SubVP UCLK-FCLK hardmins, deep-sleep DCEF clock, and display count.

## Control Flow

Each public command logs intent, packs parameters into the firmware-defined bit layout, and calls the central transaction helper. Hard-min by frequency sends `(clk << 16) | freq_mhz`, then polls `ReturnHardMinStatus` until the bit for the requested PPCLK is set or a one-second local budget expires. Idle, active, and SubVP UCLK/FCLK hardmins pack UCLK into the lower 16 bits and FCLK into the upper 16 bits. DPM queries use DPM level `0xFF` to query level/feature metadata and normal levels to query frequencies.

## Dependencies

The file includes its own public header, `clk_mgr_internal.h`, `reg_helper.h`, `dalsmc.h`, and `dcn401_smu14_driver_if.h`. It depends on register helper macros, SMU trace macros, logger macros, timing helpers, and the PPCLK/table/message constants from the two DCN401 firmware interface headers.

## Integration Points

`dcn401_clk_mgr.c` calls these helpers during clock initialization, memory-clock state refresh, watermark notification, display-count updates, hard-min programming, UCLK/FCLK pstate changes, FAMS/DRR setup, PME workaround, and DPM/DC-mode limit discovery. The helpers are the only layer in this subset that directly touches the DCN401 DAL SMU message registers.

## Risks

The message transport treats any non-OK response as false but does not always log the response code, which can make firmware failures harder to diagnose. Hard-min polling assumes the response bit position maps directly to `PPCLK_e`. Parameter packing comments say "32:16" for a 32-bit field where the actual upper half is bits 31:16. Static inspection found an apparent build error in `dcn401_smu_get_hard_min_status()`: `uint32_t param = 0;` appears twice in the same scope. That should be resolved before this file can compile as shown.

## Test and Build Signals

Build validation should compile this file directly enough to catch duplicate local declarations and prototype mismatches against `dcn401_clk_mgr_smu_msg.h`. Runtime validation should include successful SMU version/header checks, DPM level queries for each PPCLK used by the clock manager, watermark table transfer, hard-min acknowledgement polling, UCLK/FCLK active and idle hardmin changes, and UMC channel fallback behavior in the caller.

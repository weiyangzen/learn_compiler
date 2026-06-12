# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn401/dcn401_clk_mgr_smu_msg.h

## Purpose

This header declares the DCN401 SMU message helper API used by the DCN401 clock manager. It separates the clock-manager decision code from the low-level DAL SMU register transaction implementation.

## Important APIs and Data Structures

- Version checks: `dcn401_smu_get_smu_version`, `dcn401_smu_check_driver_if_version`, and `dcn401_smu_check_msg_header_version`.
- Pstate controls: `dcn401_smu_send_fclk_pstate_message`, `dcn401_smu_send_uclk_pstate_message`, and `dcn401_smu_send_cab_for_uclk_message`.
- Watermark transfer helpers: `dcn401_smu_set_dram_addr_high`, `dcn401_smu_set_dram_addr_low`, and `dcn401_smu_transfer_wm_table_dram_2_smu`.
- Clock and hard-min controls: `dcn401_smu_set_hard_min_by_freq`, idle/active/SubVP UCLK-FCLK hardmin setters, `dcn401_smu_set_min_deep_sleep_dcef_clk`, and `dcn401_smu_set_num_of_displays`.
- Coordination helpers: `dcn401_smu_wait_for_dmub_ack_mclk`, `dcn401_smu_indicate_drr_status`, and `dcn401_smu_set_pme_workaround`.
- Query helpers: `dcn401_smu_get_num_of_umc_channels`, `dcn401_smu_get_dc_mode_max_dpm_freq`, and `dcn401_smu_get_dpm_freq_by_index`.

## Control Flow

The header does not define control flow. It exposes a synchronous command API: callers issue one helper call per firmware command and receive either a boolean success value, an unsigned response, or no return value when the command is treated as fire-and-log.

## Dependencies

It includes `os_types.h` and `core_types.h`, and forward declares `struct clk_mgr_internal`. The implementation depends on message IDs in `dalsmc.h` and PPCLK/table constants in `dcn401_smu14_driver_if.h`, but those are intentionally not exposed through this header.

## Integration Points

`dcn401_clk_mgr.c` is the primary consumer. This header is the boundary between display clock policy and the PMFW register mailbox. It also makes the SMU helper functions unit-addressable for any future DCN401-specific code that needs DPM queries or firmware state changes.

## Risks

Several functions return `void` even though the underlying transport can fail, so callers cannot always react to firmware rejection. Frequency units differ by function: hard-min uses MHz input and returns a firmware response described as actual frequency, while DPM queries also return MHz. Callers must perform kHz/MHz conversion consistently.

## Test and Build Signals

Build validation should ensure all declarations match definitions in `dcn401_clk_mgr_smu_msg.c` and all consumers include the necessary type definitions. Runtime signals include version-check success during clock initialization, nonzero DPM query responses, and hard-min functions returning plausible frequencies to the caller.

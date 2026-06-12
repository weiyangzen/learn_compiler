# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn35/dcn35_smu.c

## Purpose

This file implements the DCN 3.5 DAL/VBIOS-to-SMU message bridge used by the display clock manager. It wraps MP1 message registers, translates display clock requests from kHz to MHz, sends clock, power, watermark, DPM table, Z-state, IPS, and host-router bandwidth messages to firmware, and returns firmware-reported values to the clock manager.

## Important APIs and Data Structures

- `dcn35_smu_wait_for_response()` polls `MP1_SMN_C2PMSG_91` until the response register leaves busy state, honoring `debug.disable_timeout`.
- `dcn35_smu_send_msg_with_param()` is the central transaction helper: wait for ready, clear response, write argument, write message ID, wait for completion, handle failure/timeout, and return the argument register.
- Public clock APIs include `dcn35_smu_set_dispclk`, `dcn35_smu_set_dprefclk`, `dcn35_smu_set_dppclk`, `dcn35_smu_set_hard_min_dcfclk`, and `dcn35_smu_set_min_deep_sleep_dcfclk`.
- Power and idle APIs include `dcn35_smu_set_display_idle_optimization`, `dcn35_smu_enable_phy_refclk_pwrdwn`, `dcn35_smu_enable_pme_wa`, `dcn35_smu_set_zstate_support`, `dcn35_smu_set_dtbclk`, `dcn35_vbios_smu_enable_48mhz_tmdp_refclk_pwrdwn`, `dcn35_smu_exit_low_power_state`, and `dcn35_smu_get_ips_supported`.
- Table-transfer APIs include `dcn35_smu_set_dram_addr_high`, `dcn35_smu_set_dram_addr_low`, `dcn35_smu_transfer_dpm_table_smu_2_dram`, and `dcn35_smu_transfer_wm_table_dram_2_smu`.
- `union dcn35_dpia_host_router_bw` packs a 16-bit host-router ID and 16-bit bandwidth in Mbps for `dcn35_smu_notify_host_router_bw`.

## Control Flow

Every public operation first checks `clk_mgr->smu_present` unless it is a direct query path that can return zero or the requested value when firmware is absent. Clock setters convert requested kHz values to ceiling MHz before sending firmware messages and multiply the returned MHz value back to kHz. Table transfers send high and low DRAM address halves before requesting SMU-to-DRAM or DRAM-to-SMU transfer. Z-state support is mapped through a switch over `enum dcn_zstate_support_state` into bitmask parameters for the `AllowZstatesEntry` message. The host-router bandwidth path packs caller input into one 32-bit argument and sends `NotifyHostRouterBW`.

## Dependencies

The file includes display core types, clock-manager internals, register helpers, DM helper declarations, `dcn35_smu.h`, MP1 register offset/mask headers, and logger types. It depends heavily on register helper macros such as `REG_READ`, `REG_WRITE`, `ASSERT`, `DC_LOG_WARNING`, `DC_LOG_SMU`, `IS_SMU_TIMEOUT`, `khz_to_mhz_ceil`, `msleep`, and `udelay`.

## Integration Points

The DCN35 clock manager calls these functions while initializing DPM tables, notifying watermark ranges, changing display/DPP/DCF clocks, entering display idle, leaving IPS, and updating low-power constraints. Firmware integration is through MP1 C2PMSG registers, with message IDs locally defined as `VBIOSSMC_MSG_*`. Memory-table integration relies on the GPU memory address stored by the clock manager and the SMU table IDs from `dcn35_smu.h`.

## Risks

The message IDs and MP1 base overrides are hard-coded with a TODO stating that real headers should be used when correct, so register/message drift against firmware is a central risk. `dcn35_smu_send_msg_with_param()` asserts on unexpected failures and only specially tolerates failed watermark table transfer, which can turn firmware protocol changes into driver assertions. Timeout handling can spin longer when `debug.disable_timeout` is set. Host-router bandwidth truncates to Mbps and stores only 16 bits, so large values or non-Mbps precision are lost.

## Test and Build Signals

Build coverage should include DCN35 display enabled with the MP 14.0.0 register headers. Runtime signals include successful SMU version reads, clock setter responses returning plausible MHz values, watermark/DPM table transfers completing without warnings, and low-power transitions issuing the expected Z-state/IPS messages. Static review found no local syntax issue in this file, but correctness depends on firmware accepting the local message IDs and register selection.

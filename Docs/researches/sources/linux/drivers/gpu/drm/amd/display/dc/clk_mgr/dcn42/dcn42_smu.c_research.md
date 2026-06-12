# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn42/dcn42_smu.c

## Purpose

This file implements the DCN42 DAL-to-PMFW SMU message layer. It wraps MP1 DAL message registers and provides clock, power, zstate, DTBCLK, table transfer, and firmware-query helpers used by the DCN42 clock manager.

## Important APIs and Data Structures

- `DAL_MSG_REG`, `DAL_RESP_REG`, and `DAL_ARG_REG` map the DCN42 message mailbox to MP1 C2PMSG registers.
- `dcn42_smu_wait_for_response()` waits until the response register is no longer `DALSMC_Result_CmdRejectedBusy`, with timeout extension under `debug.disable_timeout`.
- `dcn42_smu_send_msg_with_param()` performs the shared message transaction and returns the argument register response.
- Public clock helpers include `dcn42_smu_set_dispclk`, `dcn42_smu_set_hard_min_dcfclk`, `dcn42_smu_set_min_deep_sleep_dcfclk`, `dcn42_smu_set_dppclk`, `dcn42_smu_get_dprefclk`, and `dcn42_smu_get_dtbclk`.
- Power/table helpers include display idle optimization, PHY refclk powerdown, PME workaround, DRAM high/low address setup, DPM/watermark table transfers, zstate support, DTBCLK enable, and PMFW version query.
- `union dcn42_dpia_host_router_bw` is defined but not used by any public function in this file.

## Control Flow

Most public functions check `clk_mgr->smu_present` and return early when firmware is absent, either preserving requested clock values or returning zero. Clock setters convert kHz to ceiling MHz before sending messages and convert firmware MHz responses back to kHz. Table transfers send the preconfigured table ID after the caller has supplied DRAM address halves. Zstate support maps display policy enum values to bitmask parameters and sends `AllowZstatesEntry`. DTBCLK enable sends a boolean argument to firmware.

## Dependencies

The file includes core display types, clock-manager internals, register helpers, DM helpers, `dcn42_smu.h`, MP 15.0.0 register offset/mask headers, and logger types. It depends on SMU timeout macros, `REG_READ`, `REG_WRITE`, `DC_LOG_WARNING`, `DC_LOG_SMU`, `khz_to_mhz_ceil`, `msleep`, and `udelay`.

## Integration Points

`dcn42_clk_mgr.c` uses this file for PMFW version detection, initial DPREF/DTB reads, runtime DISPCLK/DPPCLK/DCFCLK programming, DPM and watermark table transfer, low-power display idle optimization, zstate controls, PME workaround, and DTBCLK enablement. Firmware integration is through locally defined DALSMC message IDs rather than an included protocol header.

## Risks

The response busy value differs from DCN35: this code treats `CmdRejectedBusy` as the wait condition and writes that value when clearing the response register. If firmware uses zero-busy semantics, transactions can misbehave. `dcn42_smu_set_display_idle_optimization()` contains a duplicated `return;` after the SMU-present guard in the viewed source, which is harmless but signals copy/paste drift. The public header declares `dcn42_vbios_smu_enable_48mhz_tmdp_refclk_pwrdwn`, but the listed C file does not define it, so linkage depends on another source or the declaration is stale.

## Test and Build Signals

Build validation should ensure every declaration in `dcn42_smu.h` has a matching definition or no references require it. Runtime validation should include PMFW version query, clock setter responses, DPREF/DTB reads, successful DPM and watermark table transfers, low-power idle messages, zstate transitions, and timeout logging on firmware rejection.

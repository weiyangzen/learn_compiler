# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn21/rn_clk_mgr_vbios_smu.c

## Purpose

This file implements Renoir VBIOS SMU mailbox helpers for DCN clock, power, PME, retraining, and PHY requests.

## Important APIs/Data Structures

- `rn_vbios_smu_get_smu_version()` queries firmware version.
- `rn_vbios_smu_set_dispclk()`, `rn_vbios_smu_set_dppclk()`, `rn_vbios_smu_set_hard_min_dcfclk()`, and `rn_vbios_smu_set_min_deep_sleep_dcfclk()` issue clock requests.
- `rn_vbios_smu_set_dcn_low_power_state()`, `rn_vbios_smu_enable_48mhz_tmdp_refclk_pwrdwn()`, `rn_vbios_smu_enable_pme_wa()`, and `rn_vbios_smu_is_periodic_retraining_disabled()` expose power-management messages.
- `rn_smu_wait_for_response()` and `rn_vbios_smu_send_msg_with_param()` implement the register mailbox transaction.

## Control Flow

Each exported helper maps a high-level request to a VBIOSSMC message ID and MHz or boolean parameter. The send helper first waits for a non-busy response, clears the response register, writes the parameter, writes the message ID, waits again, reports timeouts through `dm_helpers_smu_timeout()`, and returns the argument register. DISPCLK and DPPCLK setters assert that returned actual clocks meet requested clocks; DCFCLK requests are gated by minimum SMU version `0x370c00`.

## Dependencies

The file depends on `clk_mgr_internal.h`, `reg_helper.h`, `dm_helpers.h`, Renoir MP register offset/mask headers, Linux delay helpers, DC logging, DMCU PSR callbacks, and SMU timeout macros.

## Integration Points

`rn_clk_mgr.c` calls these helpers for all RN runtime clock and low-power transitions. The DMCU integration updates PSR wait loops after actual DISPCLK changes. SMU version and periodic retraining queries feed constructor-time policy and watermark selection.

## Risks

The mailbox has long fixed retry loops and reports busy/timeout conditions after hardware polling; firmware stalls can delay clock updates significantly. Return values of `-1` become kHz-scaled negative values in some callers if not handled carefully. Version gates mean older firmware silently skips DCF hard-min and deep-sleep requests. Message IDs are local constants and must match PMFW.

## Test/Build Signals

Build success requires MP 12.0.0 register definitions and DC logging/timeout helpers. Runtime signals include successful SMU version reads, clock setters returning actual frequencies at or above requested values, no SMU timeout reports, and correct low-power display-count behavior.

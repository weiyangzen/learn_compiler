# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn301/dcn301_smu.c

## Purpose

This file implements Van Gogh/DCN 3.0.1 VBIOS SMU mailbox helpers for display clocks, DPM and watermark table transfers, display idle optimization, PHY reference powerdown, and PME workaround.

## Important APIs/Data Structures

- `dcn301_smu_get_smu_version()` queries PMFW version.
- Clock setters include DISPCLK, DPREFCLK, hard-min DCFCLK, min deep-sleep DCFCLK, and DPPCLK.
- Table functions set high/low VBIOS DRAM addresses and transfer DPM or watermark tables.
- `dcn301_smu_set_display_idle_optimization()` and `dcn301_smu_enable_phy_refclk_pwrdwn()` program idle optimization bitfields.
- `dcn301_smu_send_msg_with_param()` and `dcn301_smu_wait_for_response()` implement the MP1 C2P mailbox transaction.

## Control Flow

Each public function packs its request into a VBIOSSMC message ID and parameter, then calls the shared send helper. The helper waits for the response register to leave busy, logs non-OK prior responses, clears the response register, writes the parameter, triggers the message, waits again, reports timeouts, and returns the response argument register. Clock setters convert kHz to MHz for firmware and return kHz.

## Dependencies

The file depends on Van Gogh IP and MP 11.5.0 register headers, `core_types.h`, `clk_mgr_internal.h`, `reg_helper.h`, `dcn301_smu.h`, `dm_helpers.h`, Linux delay helpers, and DC logging.

## Integration Points

`vg_clk_mgr.c` calls these helpers for all Van Gogh clock updates, low-power idle optimization, DPM table retrieval, watermark table transfer, and PME workaround. The SMU table IDs and data layouts come from `dcn301_smu.h`.

## Risks

Some message IDs are commented out or noted as unavailable, reflecting an ASIC-specific subset of firmware functionality. Mailbox busy returns can propagate as `-1` scaled to kHz by callers if unchecked. The helper relies on fixed MP1 C2P registers and local message IDs matching PMFW. DPREFCLK programming includes a TODO for DP DTO handling.

## Test/Build Signals

Build signals include successful use of Van Gogh MP register headers and `dcn301_smu.h` table IDs. Runtime signals include a nonzero SMU version, successful DPM and watermark table transfers, stable clock setter returns, and no SMU timeout reports.

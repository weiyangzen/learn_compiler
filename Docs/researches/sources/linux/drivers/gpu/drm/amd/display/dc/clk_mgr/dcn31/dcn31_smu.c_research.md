# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn31/dcn31_smu.c

## Purpose

This file implements DCN31 VBIOS SMU mailbox helpers for display clocks, DPM/watermark table transfers, display idle optimization, Z-state entry control, DTBCLK control, PHY reference powerdown, and PME workaround.

## Important APIs/Data Structures

- `dcn31_smu_get_smu_version()` queries firmware version.
- Clock APIs set DISPCLK, DPREFCLK, hard-min DCFCLK, min deep-sleep DCFCLK, and DPPCLK.
- Table APIs set high/low VBIOS DRAM addresses and transfer DPM or watermark tables.
- Power APIs include display idle optimization, PHY reference powerdown, PME workaround, Z-state support, and DTBCLK enable.
- `dcn31_smu_send_msg_with_param()` and `dcn31_smu_wait_for_response()` implement the MP1 C2P mailbox protocol.

## Control Flow

The send helper waits for the response register to leave busy, clears it, writes the parameter, writes the message ID, waits for completion, handles explicit failed watermark transfer by logging and restoring OK status, reports timeouts, and returns the response argument register. Public helpers guard most operations on `clk_mgr->smu_present`; DCF hard-min/deep-sleep and display idle optimization also honor debug p-state enablement. Z-state support maps DCN support enum values to allow/disallow message IDs and parameters, with a debug flag limiting Z10-only support.

## Dependencies

The file depends on `dcn31_smu.h`, Yellow Carp MP 13.0.2 register headers, `clk_mgr_internal.h`, `reg_helper.h`, `dm_helpers.h`, DC logging, and SMU timeout macros.

## Integration Points

`dcn31_clk_mgr.c` calls these helpers for all DCN31 SMU-facing clock, power, DPM table, watermark, Z-state, and DTBCLK operations. The table IDs and struct layouts are defined in `dcn31_smu.h`.

## Risks

SMU-present and debug p-state guards mean some calls return requested values or `-1` without programming firmware, which callers must tolerate. Watermark transfer failure has a special non-fatal path, but other SMU failures assert or report timeout. Message IDs and bitfield packing must match PMFW. Z-state policy depends on debug flags and can silently downgrade support to disallow.

## Test/Build Signals

Build signals include successful register macro use and linkage with DCN31 clock manager. Runtime signals include SMU version read success, accepted DPM/watermark transfers, working Z-state allow/disallow messages, DTBCLK toggles, and no SMU timeout reports during clock updates.

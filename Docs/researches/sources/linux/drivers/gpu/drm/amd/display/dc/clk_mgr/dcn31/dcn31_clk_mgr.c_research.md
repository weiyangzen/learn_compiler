# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn31/dcn31_clk_mgr.c

## Purpose

This file implements the DCN 3.1 clock manager for Yellow Carp-class hardware. It manages SMU display clock requests, Z-state and DTBCLK control, display idle optimization, DMUB clock notifications, watermark transfer, and SMU-derived bandwidth parameters.

## Important APIs/Data Structures

- `dcn31_clk_mgr_construct()` constructs `struct clk_mgr_dcn31`, allocates GPU-visible SMU tables, queries SMU version and DPM data, and populates bandwidth parameters.
- `dcn31_update_clocks()` is the main runtime update callback.
- `dcn31_init_clocks()` resets clock state while preserving reference DTBCLK.
- `dcn31_notify_wm_ranges()` fills `struct dcn31_watermarks` and transfers it to SMU.
- `dcn31_clk_mgr_helper_populate_bw_params()` maps `DpmClocks_t` and BIOS memory info into `clk_bw_params`.
- `dcn31_get_dtb_ref_freq_khz()` exposes the reference DTB clock.

## Control Flow

Construction allocates a watermark table and temporary DPM table in GPU memory with dummy fallbacks, reads SMU version, computes dentist VCO, selects DDR5 or LPDDR5 watermark defaults, sets DPREFCLK and DTB reference clocks, reads spread-spectrum info, and optionally retrieves DPM clocks when debug p-state support is enabled. Runtime updates first handle Z-state support and DTBCLK enable/disable based on `safe_to_lower`, transition display idle state, send DCF/deep-sleep/DISP/DPP clock requests through SMU, apply an OTG disable workaround around DISPCLK changes for inactive/virtual streams, sequence DPP DTO updates, and notify DMUB of the latest clocks.

## Dependencies

The file depends on `dcn31_smu.h`, `dcn31_clk_mgr.h`, DCN20 DPP DTO helpers, DCE DP reference helpers, DCN30 shared declarations, DMUB command infrastructure, link service helpers, Yellow Carp register offsets, DCCG, GPU memory helpers, BIOS integrated info, and DC debug flags.

## Integration Points

`dcn31_funcs` plugs into DC for clock update/init, DP and DTB reference queries, PME workaround, clock equality, watermark notification, and low-power entry. It integrates with SMU through `dcn31_smu.c`, with DMUB via `DMUB_CMD__CLK_MGR_NOTIFY_CLOCKS`, and with periodic detection through Z-state changes.

## Risks

The update path interleaves power-state, Z-state, DTBCLK, DISPCLK, DPPCLK, and DMUB notification behavior; ordering bugs can affect display stability or power entry. Watermark and DPM table transfer requires valid GPU memory and a matching PMFW ABI. DPM parsing is gated by debug p-state settings, so behavior differs across debug configurations. The OTG workaround touches timing generators for DPMS-off or virtual streams and must match pipe topology assumptions.

## Test/Build Signals

Build signals include successful compilation against DCN31 SMU structs, DMUB command definitions, and Yellow Carp register macros. Runtime signals include nonzero SMU version, valid DPM logs when p-state is enabled, successful watermark transfer, correct DMUB clock notification, stable Z-state/DTBCLK transitions, and no underflow during DISPCLK/DPPCLK changes.

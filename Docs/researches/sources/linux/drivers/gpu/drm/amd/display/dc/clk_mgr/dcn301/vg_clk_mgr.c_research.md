# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn301/vg_clk_mgr.c

## Purpose

This file implements the Van Gogh/DCN301 clock manager. It handles SMU-driven display clock updates, low-power display idle optimization, GPU-memory DPM and watermark table exchange, bandwidth parameter population, and boot clock snapshots.

## Important APIs/Data Structures

- `vg_clk_mgr_construct()` constructs `struct clk_mgr_vgh`, allocates watermark/DPM transfer buffers, queries SMU, and populates bandwidth parameters.
- `vg_update_clocks()` applies runtime DCF/DPP/DISP/deep-sleep clock changes.
- `vg_notify_wm_ranges()` fills a `struct watermarks` table and transfers it to SMU.
- `vg_clk_mgr_helper_populate_bw_params()` derives `clk_bw_params` from `struct vg_dpm_clocks` and BIOS memory info.
- `vg_get_dpm_table_from_smu()` retrieves firmware DPM data into a GPU-visible table.
- `vg_clk_mgr_destroy()` frees the watermark transfer buffer.

## Control Flow

Construction allocates GPU-visible watermark and DPM buffers with dummy fallbacks, reads SMU version, computes dentist VCO from clock registers, selects DDR4 or LPDDR5 watermark defaults, captures boot registers, sets DPREFCLK, reads spread spectrum, retrieves the DPM table from SMU, and populates bandwidth parameters. Runtime updates manage low-power versus mission mode by sending display idle optimization bitfields, update DCF and deep-sleep DCF hard mins unless debug disables minimum FCLK, clamp DPPCLK to at least 100 MHz, set DISPCLK, set DPPCLK, and update DPP DTOs in the correct raise/lower order.

## Dependencies

The file depends on `dcn301_smu.h`, DCN20 DPP DTO helpers, DCE DP reference helpers, Van Gogh clock/register offset headers, DML DCN20 FPU watermark helpers, DCCG, BIOS integrated info, GPU memory allocation helpers, and DC debug flags.

## Integration Points

`vg_funcs` integrates with DC through update, init, PME, clock equality, and watermark notification callbacks. It exchanges DPM and watermark data with SMU through `dcn301_smu.c` and uses DCCG for per-DPP DTO programming.

## Risks

The raw source contains a duplicated `struct dcn301_clk_internal internal = {0};` declaration in `vg_dump_clk_registers()`, which would be a build risk in this snapshot unless hidden by context not shown here. DPM/watermark allocation fallback uses dummy tables with zero GPU addresses, meaning SMU transfers are skipped. Bandwidth population assumes valid enabled-level counts and voltage mapping. Low-power decisions rely on active-display workarounds for TMDS and DIG state.

## Test/Build Signals

Build signals include successful compilation against Van Gogh register headers and no duplicate declaration errors. Runtime signals include nonzero SMU version, DPM table transfer filling clock levels, watermark table transfer, stable display idle transitions, and DPP DTO updates without underflow.

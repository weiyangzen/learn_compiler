# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn21/rn_clk_mgr.c

## Purpose

This file implements the Renoir/Green Sardine DCN 2.1 clock manager. It manages low-power state transitions, VBIOS SMU clock requests, DPP DTO sequencing, watermark range construction, DPM table-derived bandwidth parameters, and clock register snapshots.

## Important APIs/Data Structures

- `rn_clk_mgr_construct()` initializes the DCN21 clock manager and bandwidth parameters.
- `rn_update_clocks()` applies runtime clock changes through RN VBIOS SMU helpers.
- `rn_update_clocks_update_dpp_dto()` updates DPP DTOs using DCCG and correct DPP instance mapping.
- `build_watermark_ranges()` converts `clk_bw_params` watermark entries into PP SMU range sets.
- `rn_clk_mgr_helper_populate_bw_params()` converts `struct dpm_clocks` and BIOS memory info into bandwidth clock tables.
- `dcn21_funcs` is the installed `clk_mgr_funcs` table.

## Control Flow

Construction selects watermark tables by memory type, ASIC revision, rank/asymmetric memory, and periodic retraining support. It reads SMU version, optionally clears debug minimum DISPCLK, computes dentist VCO from PLL registers, captures boot clock registers, reads spread spectrum, populates bandwidth parameters from PP SMU DPM tables when available, and enables 48 MHz reference clock powerdown on supported firmware. Runtime updates toggle DCN low-power versus mission mode based on `safe_to_lower` and active display count, send hard-min DCF/deep-sleep requests, clamps low DPPCLK to 100 MHz, programs DISPCLK and DPPCLK through SMU, updates DPP DTOs in safe order, and updates DMCU PSR wait loops.

## Dependencies

The file depends on Renoir CLK and IP offset headers, `rn_clk_mgr_vbios_smu.h`, DCCG, DCE DP reference helpers, DCN20 DPP DTO conventions, DML FPU watermark helpers, PP SMU RN callbacks, BIOS integrated information, and DC debug/config flags.

## Integration Points

It plugs into DC through `dcn21_funcs`, including update, init, low-power, watermark notification, clock equality, link-rate notification, and PME workaround callbacks. It sends clock and power messages via `rn_clk_mgr_vbios_smu.c`, sends PP SMU watermark ranges through `pp_smu->rn_funcs.set_wm_ranges`, and uses DCCG for per-pipe DTO programming.

## Risks

Low-power entry uses display-count workarounds for HDMI/DVI and DIG state; incorrect counts can leave clocks high or power down too aggressively. DPM table parsing assumes FCLK entries are filled in reverse order and voltage matches are present. Watermark selection varies by memory type, rank, ASIC revision, and retraining support. The DPPCLK clamp and zero-clock fallback are workarounds that can hide invalid bandwidth inputs.

## Test/Build Signals

Build signals include successful references to RN SMU helpers, watermark tables, and DPM clock structures. Runtime signals include SMU version readout, stable display-off/on transitions, correct watermark range notification, DPP DTO updates without underflow, and link-rate changes causing PHYCLK SMU requests.

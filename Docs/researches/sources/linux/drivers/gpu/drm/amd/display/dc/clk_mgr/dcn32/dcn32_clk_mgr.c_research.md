# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn32/dcn32_clk_mgr.c

## Purpose
This file implements the DCN 3.2 clock manager. It initializes clocks from SMU DPM queries, manages runtime clock and memory-clock policy, programs DPP/DTB DTOs and dentist dividers, transfers watermark ranges, and constructs/destructs the generic `clk_mgr_internal` for DCN32/DCN321 variants.

## Important APIs/Data Structures
- `dcn32_init_clocks()` detects SMU/DPM presence, queries DCFCLK/SOCCLK/DTBCLK/DISPCLK/DPPCLK/UCLK/FCLK levels, applies DC-mode limits, clamps display clocks to 1950 MHz, and builds the watermark range table through FPU code.
- `dcn32_update_clocks()` is the main transition path for display clocks, memory clock p-state support, FCLK p-state support, CAB ways, DMCUB MCLK acknowledgement, DTBCLK, dentist programming, and DPP DTOs.
- `dcn32_update_clocks_update_dpp_dto()` and `dcn32_update_clocks_update_dtb_dto()` program DCCG DTOs.
- `dcn32_update_clocks_update_dentist()` sequences DISPCLK dentist divider changes, including special handling around divider 127 and optional direct register override.
- `dcn32_notify_wm_ranges()` fills `WatermarksExternal_t` and transfers it through SMU.
- `dcn32_clk_mgr_construct()` selects register maps for DCN32 vs DCN321, reads boot clocks, allocates `bw_params` and the watermark table, and initializes reference/VCO values.

## Control Flow
Initialization queries SMU version and interface compatibility first; if SMU is absent, it leaves early. When DPM is present, it populates clock tables and memory states; otherwise it patches defaults. Runtime updates handle forced reset and p-state support changes, update hard-min UCLK/FCLK behavior, adjust clocks to exact dentist-supported frequencies, then order DPP DTO and dentist updates based on whether DPPCLK is being lowered or raised. DTBCLK requests are sent as hard-min DTBCLK messages when reference clock switching is enabled. The update path can also emit automatic DPM test logs and update DMCU PSR wait loop after DISPCLK changes.

## Dependencies
The file depends on DCN32 SMU message wrappers, DCN30 SMU helpers, DCE/DCN20/DCN31 clock helpers, DC resource/link/state types, DML FPU helpers, register definitions for DCN 3.2, `dm_helpers`, DCCG, DMCU, and SMU13 driver-interface watermark types.

## Integration Points
`dcn32_funcs` exposes clock update/init, register dump, watermark notification, memory-clock min/max controls, SMU presence query, PME workaround, and dentist readback to the generic display core. SMU integration uses both DCN30 common wrappers and DCN32-specific messages. DML updates consume the populated `bw_params`; DCCG and DMCU consume final display clock state.

## Risks
This path coordinates several firmware/hardware domains, so sequencing regressions can cause underflow, incorrect DTO ratios, or memory p-state stalls. Hard-min status waits can time out. DPM table queries can return fine-grained or failed results, and missing memclk/fclk levels require fallback patching. Divider 127 workarounds depend on stream encoder FIFO callbacks. Runtime mutation of `new_clocks` to exact dentist frequencies may surprise callers if not expected.

## Test/Build Signals
Build coverage requires DCN32 register lists, DML FPU functions, and SMU message helpers. Runtime signals include successful SMU version/interface checks, populated DPM level counts, sane boot register dumps, watermark transfer success, hard-min status completion, absence of MCLK/FCLK timeout logs, and stable display output through clock increases/decreases and SubVP/CAB scenarios.

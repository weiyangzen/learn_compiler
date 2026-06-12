# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn30/dcn30_clk_mgr.c

## Purpose

This file implements the DCN 3.0 clock manager. It initializes SMU-discovered clock tables, builds and transfers watermark ranges, updates runtime clock hard-mins through DALSMC messages, handles memory-clock constraints, and reuses DCN2 dentist/DPP DTO programming.

## Important APIs/Data Structures

- `dcn3_clk_mgr_construct()` allocates bandwidth parameters and a GPU-visible watermark table, sets register metadata, and initializes VCO/DPREFCLK state.
- `dcn3_init_clocks()` detects SMU presence, checks firmware interface versions, queries DPM levels, and builds watermark ranges.
- `dcn3_update_clocks()` is the main update callback.
- `dcn3_init_single_clock()` queries one PPCLK domain's DPM levels from SMU.
- `dcn3_notify_wm_ranges()` writes `WatermarksExternal_t` rows and transfers them to SMU.
- `dcn3_get_memclk_states_from_smu()` refreshes UCLK states and updates the bandwidth bounding box.

## Control Flow

Construction assigns `dcn3_funcs`, register tables, DCCG, VCO defaults, spread-spectrum state, and GPU memory for watermark transfers. Initialization clears clocks, probes SMU unless forced absent, validates driver/message versions, queries DCF/DTB/SOC/DISP/DPP/PHY/UCLK DPM levels, sets deep-sleep DCEF min to zero, and builds watermark ranges through FPU helpers. Runtime updates early-out if SMU is absent, notify display count, send hard-min requests for DCF, DPP, DISP, PHY, and UCLK as needed, manage p-state unsupported modes by constraining UCLK, then program dentist and DPP DTOs in safe order.

## Dependencies

The file depends on DCN30/NBIO/DPCS/MMHUB register headers, `dcn30_clk_mgr_smu_msg.h`, `dcn30_smu11_driver_if.h`, DCN20 shared helpers, DCE DP reference helpers, DML DCN30 FPU helpers, DCCG, GPU memory allocation helpers, and DC resource bounding-box callbacks.

## Integration Points

The `dcn3_funcs` table integrates with DC clock updates, watermark notifications, memory-clock min/max operations, link-rate PHYCLK updates, PME workaround, SMU-presence queries, and SmartMux switch forwarding. It passes firmware tables through GPU memory and uses SMU DALSMC mailbox helpers for clock and table requests.

## Risks

Most runtime behavior is gated by `smu_present`; if detection fails, clock updates become no-ops. Watermark transfer relies on a valid GPU address and matching `WatermarksExternal_t` firmware layout. UCLK p-state constraints are subtle, especially with DC-mode softmax and unsupported p-state switching. The constructor does not free already allocated bandwidth params if later watermark allocation fails, so initialization failure handling is coarse.

## Test/Build Signals

Build signals include successful compilation of DCN30 register macros, SMU interface structs, and FPU helper calls. Runtime signals include SMU version/interface checks, populated DPM clock tables, successful watermark transfer, updated bandwidth bounding box after UCLK refresh, and no underflow while toggling p-state support or lowering DPPCLK.

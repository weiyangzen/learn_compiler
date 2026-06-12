# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn32/dcn32_fpu.h

## Purpose
This header declares the FPU-protected DCN 3.2 bandwidth, watermark, clock bounding-box, SubVP, FPO, and DLG calculation helpers. It is the exported interface from the large `dcn32_fpu.c` implementation to the surrounding DC resource and clock-management code.

## Important APIs/Data Structures
- Include guard: `__DCN32_FPU_H__`.
- Includes `clk_mgr_internal.h` for clock-manager state.
- Validation and programming APIs: `dcn32_internal_validate_bw()` and `dcn32_calculate_wm_and_dlg_fpu()`.
- Clock and bounding-box APIs: `dcn32_build_wm_range_table_fpu()`, `dcn32_update_bw_bounding_box_fpu()`, `dcn32_patch_dpm_table()`, `dcn32_set_clock_limits()`, and `dcn32_override_min_req_memclk()`.
- SubVP/FPO helpers: `dcn32_helper_populate_phantom_dlg_params()`, `dcn32_set_phantom_stream_timing()`, `dcn32_find_dummy_latency_index_for_fw_based_mclk_switch()`, `dcn32_assign_fpo_vactive_candidate()`, and `dcn32_find_vactive_pipe()`.
- Pipe input helper: `dcn32_zero_pipe_dcc_fraction()`.

## Control Flow
The header has no executable flow. It groups FPU-only routines that callers invoke inside the display core's floating-point guarded sections. Typical usage is to update the bounding box from clock firmware data, validate bandwidth for a proposed `dc_state`, then calculate watermarks, DLG, TTU, RQ, and clock outputs for programming.

## Dependencies
- Depends on type declarations from the AMD display stack: `struct dc`, `struct dc_state`, `struct pipe_ctx`, `struct dc_stream_state`, `struct clk_bw_params`, `display_e2e_pipe_params_st`, and `_vcs_dpi_soc_bounding_box_st`.
- Depends on the clock-manager internal header and the broader DML/DC resource include graph used by the implementation.
- All functions are semantically tied to FPU access rules, as the implementation calls `dc_assert_fp_enabled()`.

## Integration Points
- Used by DCN 3.2 resource validation and programming paths to bridge DML results into DC pipe resources and clock/watermark state.
- Clock-manager code uses the watermark range and DPM table helpers to prepare PMFW-facing watermark sets.
- SubVP and FPO orchestration code uses the phantom timing and candidate-selection helpers during MCLK-switch validation.
- The DLG calculation entry point integrates with DML RQ/DLG function pointers to produce per-pipe register payloads.

## Risks
- These APIs mutate large shared state objects in place; call ordering and FPU guard discipline are part of the contract.
- Several functions take parallel pipe arrays and pipe counts, so stale arrays after pipe splits, merges, or phantom-pipe insertion can misprogram bandwidth state.
- Header signatures expose complex policy decisions without return detail for several helpers; callers must inspect `dc_state`, `bw_ctx`, and stream status fields after calls.
- Any type or signature change can ripple through DCN 3.2 resource, clock, SubVP, and validation code.

## Test/Build Signals
- Build signal: consumers must compile with all AMD DC/DML type declarations visible and link to `dcn32_fpu.c`.
- Runtime signal: calls should occur only with FP enabled; implementation assertions catch incorrect context.
- Validation coverage should exercise bandwidth validation, watermark table generation, bounding-box update from firmware clocks, pipe split/merge, SubVP phantom timing, FPO vblank stretch, and DLG/RQ register generation.

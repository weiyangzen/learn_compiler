# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn32/dcn32_fpu.c

## Purpose
This file implements DCN 3.2 floating-point bandwidth validation, SOC/IP bounding-box construction, watermark calculation, DLG/RQ register preparation, pipe split/merge handling, SubVP phantom-pipe scheduling, and firmware-based MCLK-switch/FPO policy. It is the main DCN 3.2 bridge between DML mathematical results and mutable DC resource/clock state.

## Important APIs/Data Structures
- Global hardware models: `dcn3_2_ip` and `dcn3_2_soc` define DCN 3.2 IP limits, clocks, latencies, buffer sizes, bandwidth percentages, and default voltage states.
- Public APIs include `dcn32_build_wm_range_table_fpu()`, `dcn32_internal_validate_bw()`, `dcn32_calculate_wm_and_dlg_fpu()`, `dcn32_update_bw_bounding_box_fpu()`, `dcn32_patch_dpm_table()`, `dcn32_helper_populate_phantom_dlg_params()`, `dcn32_set_phantom_stream_timing()`, `dcn32_find_dummy_latency_index_for_fw_based_mclk_switch()`, `dcn32_zero_pipe_dcc_fraction()`, `dcn32_assign_fpo_vactive_candidate()`, `dcn32_find_vactive_pipe()`, `dcn32_set_clock_limits()`, and `dcn32_override_min_req_memclk()`.
- Static policy data includes SubVP high-refresh and active-margin allow lists.
- Internal helpers manage voltage-table entries, synthetic SOC states, watermark sets, SubVP schedulability, pipe slice tables, ODM/MPC split and merge flags, phantom-pipe DLG fields, DPM table cleanup, and FPO candidate selection.

## Control Flow
- Bounding-box setup starts from default `dcn3_2_soc`/`dcn3_2_ip`, applies debug and BIOS overrides, patches missing DPM values, builds clock-limit states from firmware-provided `clk_bw_params`, then reinitializes DML with `DML_PROJECT_DCN32`.
- `dcn32_internal_validate_bw()` removes existing phantom state, resets stream slice counts, populates DML pipes, sets max prefetch ratio policy, runs DML voltage selection, applies split/merge flags, validates DSC, optionally repopulates pipes, and returns the selected pipe count and voltage level.
- Full validation can enter `dcn32_full_validate_bw_helper()`, which first tries p-state-friendly prefetch policy, applies merge/split flags, attempts SubVP phantom-pipe insertion when ordinary MCLK switching is unsupported or forced, validates static SubVP scheduling, and may retry ODM power optimization.
- SubVP control flow chooses eligible pipes, adds phantom pipes, recomputes DML, checks SubVP + SubVP, SubVP + VBLANK, and SubVP + DRR schedulability, assigns SubVP indices, and records phantom DLG timing before hardware programming.
- `dcn32_calculate_wm_and_dlg_fpu()` resolves dummy latency and FPO behavior, calculates watermark sets A/B/C/D, adjusts clocks and latency inputs, calculates per-pipe DLG/RQ/TTU register structures through DML function pointers, and stores resulting clocks, MALL sizes, DET sizes, and pipe flags in `context->bw_ctx` and `pipe_ctx`.
- Pipe topology helpers translate DML split/merge decisions into DC pipe chains for ODM and MPC, either through slice-count resource APIs or legacy manual pipe linking.

## Dependencies
- Includes `dcn32_fpu.h`, `dcn32_resource.h`, `dcn20_resource.h`, `display_mode_vba_util_32.h`, `display_mode_vba_32.h`, `dcn32_smu13_driver_if.h`, `dcn30_resource.h`, `link_service.h`, and `dc_state_priv.h`.
- Relies heavily on DML getter functions such as `dml_get_voltage_level()`, `get_vstartup()`, `get_vupdate_offset()`, `get_det_buffer_size_kbytes()`, `get_surface_size_in_mall()`, watermark getters, SubVP MALL line getters, and calculated clock getters.
- Uses DC resource helpers for pipe population, slice-count updates, DSC acquisition/validation, scaling/test-pattern parameter building, phantom stream management, and pipe type inspection.
- Uses clock-manager `bw_params`, PMFW watermark definitions, debug overrides, BIOS VRAM information, link service 128b/132b checks, and `dc_assert_fp_enabled()` in FPU-sensitive public paths.

## Integration Points
- Sits between high-level atomic/display-state validation and low-level hardware programming for DCN 3.2.
- Writes selected clocks, watermark sets, p-state/FCLK support flags, DPP/DET settings, MALL allocation sizes, DLG/TTU/RQ register values, and per-pipe SubVP/FPO state into `dc_state`.
- Integrates with PMFW through watermark range tables and dummy p-state latency tables.
- Integrates with DML2 options by copying clock table and bounding-box overrides for consumers that use DML2 paths.
- Coordinates with resource pool callbacks for `populate_dml_pipes()`, `add_phantom_pipes()`, `set_mcif_arb_params()`, and `update_soc_for_wm_a()`.

## Risks
- This file mutates global `dcn3_2_soc` and `dcn3_2_ip`; bounding-box changes are process-wide for the DCN 3.2 DML instance and must be sequenced carefully.
- Validation depends on exact pipe-index alignment between DC resource pipes and compacted DML pipes. Split, merge, ODM, MPC, and phantom-pipe changes can make stale pipe arrays unsafe.
- SubVP and FPO policy has many display-configuration gates: refresh rate, native scaling, VRR/Freesync state, PSR capability, cursor limits, rotation, MPO, test patterns, GECC, and available free pipes.
- Dummy p-state and FCLK latency substitution intentionally re-run validation and then restore state; missing a restore path can leave incorrect latency assumptions for later calculations.
- Watermark and DPM table construction mixes firmware-reported clocks, debug overrides, synthetic states, and legacy/new mechanisms; malformed or zero clock tables can collapse validation coverage.
- Register generation is delegated through DML function pointers after several possible revalidations, so failure to repopulate pipes after topology changes can result in incorrect DLG/RQ programming.

## Test/Build Signals
- Build signal: successful compilation requires the DCN 3.2 resource, DML VBA, clock-manager, link-service, and state-private headers and all referenced helpers.
- Assertion signal: `dc_assert_fp_enabled()` failures indicate calls outside the required FPU context; `ASSERT()` failures often indicate invalid pipe topology, unsupported splits, missing DSC resources, or impossible dummy-latency selection.
- Validation signal: `dcn32_internal_validate_bw()` should return a supported voltage level below `soc.num_states` and a repopulated pipe count matching the programmed context.
- Runtime coverage should include single and multi-stream modes, ODM/MPC split and merge, DSC, writeback arbitration, SubVP single/SubVP+SubVP/SubVP+VBLANK/SubVP+DRR, FPO vblank stretch, VRR/Freesync gating, PSR interactions, firmware clock tables with missing entries, and MALL/DET allocation accounting.

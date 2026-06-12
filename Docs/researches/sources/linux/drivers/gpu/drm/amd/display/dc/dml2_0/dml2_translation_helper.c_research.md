# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_translation_helper.c

## Purpose
This file translates AMD DC display state and legacy DML bounding-box data into DML2.0 display, IP, SoC, and clock-state structures. It is the main adapter between `dc_state`/`pipe_ctx` resources and `struct dml_display_cfg_st` consumed by the display mode library.

## Important APIs and data structures
- `dml2_init_ip_params()`, `dml2_init_socbb_params()`, and `dml2_init_soc_states()` build native DML2 IP/SOC tables for project-specific DCN versions and user overrides.
- `dml2_translate_ip_params()`, `dml2_translate_socbb_params()`, and `dml2_translate_soc_states()` copy legacy `dc->dml` inputs into DML2 structures.
- `map_dc_state_into_dml_display_cfg()` walks streams and planes, populating timing/output/writeback/surface/plane arrays and DML-to-DC mapping scratch.
- `dml2_update_pipe_ctx_dchub_regs()` copies generated RQ/DLG/TTU register structs back into `pipe_ctx`.
- Important internal helpers populate timing, output, dummy surfaces/planes, real surfaces/planes, writeback data, HPO encoder mapping, and plane/stream ID mappings.

## Control flow
Native initialization selects hardcoded IP and SOC defaults by `dml_project_id`, then applies bounding-box overrides and clock-table overrides. DCN35/DCN36/DCN351 use independent copied states, while other projects call the policy state synthesizer.

The display mapping flow clears mapping validity flags, sets VM policy based on IP settings, builds pipe-to-plane-index mapping, records HPO DP2 encoder/link mapping, then iterates streams. Each stream gets timing, output, writeback, forced ODM policy, and stream-ID mapping. Streams with no planes receive dummy surface/plane entries. Streams with planes receive format, tiling, DCC, scaler, cursor, rotation, MALL, and blending/timing data, with extra timing/output entries for multi-plane blending cases.

## Dependencies
The file includes `display_mode_core.h`, `dml2_internal_types.h`, and `dml2_translation_helper.h`. It depends on DC resource helpers such as `resource_build_scaling_params()`, signal helpers such as `dc_is_dp_signal()`, stream SubVP classification such as `dc_state_get_stream_subvp_type()`, and DML policy/state types from the core headers.

## Integration points
`dml2_wrapper.c` and `dml2_wrapper_fpu.c` call the initialization functions during DML2 creation/reinit and mode validation. `dml2_utils.c` uses the generated mapping to find DML pipe indices and later copies DCHUB register outputs into hardware contexts.

## Risks
- Mapping assumes stable stream IDs, plane positions, and scratch mapping arrays sized for `__DML2_WRAPPER_MAX_STREAMS_PLANES__`.
- Several fields are hardcoded or project-specific, including DLG ref clock, DP lanes, DSC input bpc, default dummy surface shape, and DCN401 tiling translation.
- `get_scaler_data_for_plane()` uses `context->res_ctx.temp_pipe` and rebuilds scaling params, so it mutates temporary shared state.
- Audio fields dereference `in->audio_info.modes`; callers must ensure stream audio info is valid or guarded elsewhere.

## Test/build signals
Build coverage exercises structure field names across DML/DC versions. Runtime signals include valid mode-support input arrays, correct HPO DP2 encoder classification, successful DML pipe to DC pipe mapping, and correct RQ/DLG/TTU register values reaching `pipe_ctx`.

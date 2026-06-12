# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/dml21_translation_helper.c

## Purpose

`dml21_translation_helper.c` implements the DML 2.1 translation layer between AMD DC state and DML2.1 input/output structures. It builds DML initialization parameters, converts streams and planes into `dml2_display_cfg`, maps DML programming results back into DC clocks/watermarks/pipes, and translates mcache and pstate programming details.

## Important APIs/Data Structures

- `dml21_populate_dml_init_params()` selects a DML project from DCN revision, fills SOC/IP data either natively or from external parameters, and applies PMO options.
- `dml21_map_dc_state_into_dml_display_cfg()` is the main DC-to-DML mapper for streams, planes, dummy planes, VM flags, unbounded requesting overrides, and force-pstate policies.
- `map_plane_to_dml21_display_cfg()` maps a DC plane and stream ID back to a DML display-config plane index.
- `dml21_copy_clocks_to_dc_state()` copies DML minimum clocks, pstate support, stutter efficiency, zstate, and SubVP prefetch clocks into `context->bw_ctx`.
- `dml21_extract_watermark_sets()` copies DML global watermark register sets A-D into DC watermark storage.
- `dml21_map_hw_resources()`, `dml21_get_pipe_mcache_config()`, `dml21_set_dc_p_state_type()`, and `dml21_init_min_clocks_for_dc_state()` translate resource mappings, mcache viewport descriptors, pstate method enums, and blank/minimum clocks.
- Static helpers translate DCN revisions, PMO debug/config options, stream timing/output/overrides, GFX swizzle modes, surface state, scaler state, plane pixel formats, TDLUT info, and dummy blank-plane parameters.

## Control Flow

Initialization starts by mapping `in_dc->ctx->dce_version` to a DML2 project. SOC/IP data is either queried through `soc_and_ip_translator` callbacks or copied from external debug parameters. PMO options are then derived from DML21 debug masks, FAMS2 enablement, SubVP disables, DRR disables, and dynamic ODM policy.

Display-config mapping clears the DML-to-DC mapping, sets VM and override flags, then iterates DC streams. Each stream gets timing, output, and override descriptors. If a stream has no planes, a dummy surface and dummy plane are generated. Otherwise, each plane is mapped to a DML plane descriptor with surface tiling/DCC, scaler viewport/ratio/taps, pixel format, rotation, immediate-flip, VM page-size overrides, TDLUT setup, and stream association.

Post-programming copyout flows from `mode_programming.programming` into DC. Clocks are copied into `bw_ctx`, watermark register sets are copied by index, mapping arrays are initialized, mcache pipe configs are filled from current pipe scaler viewports, and pstate method enums are converted into DC `p_state_type` values.

## Dependencies

The file includes DML21 wrapper/internal headers, `dml2_core_dcn4_calcs.h`, `soc_and_ip_translator.h`, and DML/DC shared types. It depends heavily on DC structures such as `dc`, `dc_state`, `dc_stream_state`, `dc_plane_state`, `pipe_ctx`, `scaler_data`, timing flags, signals, audio info, debug options, and callback tables in `dml2_configuration_options`.

It also depends on DML2.1 structures and enums for display config, PMO options, source formats, swizzle modes, timing DSC settings, output encoders/formats, pstate strategies, DCHUB watermark registers, and mcache descriptors.

## Integration Points

This file is the main integration surface between the DC driver and the DML2.1 core invoked by `dml21_wrapper_fpu.c`. The wrapper calls it before `dml2_check_mode_supported()` or `dml2_build_mode_programming()` and after programming succeeds to populate DC bandwidth state.

It also integrates with callbacks for scaling parameter construction, FPO flicker detection, SOC/IP translation, stream and plane identity lookup, SubVP phantom handling, and mcache programming. These callbacks must provide consistent DC object identity because mapping is pointer and ID based.

## Risks

The stream and plane mapping logic uses fixed arrays of `__DML2_WRAPPER_MAX_STREAMS_PLANES__`; stream/plane counts or stale mapping entries can produce invalid indexes.

The code uses `UINT_MAX` and negative sentinel-style returns through unsigned return types in mapping paths. Callers compare results to `INVALID` in some places, so sentinel handling must remain consistent.

Timing conversion has many special cases: DSC padding, 3D frame packing, interlace, DRR limits, hardware vtotal caps, and flicker-detection callbacks. Incorrect input state can skew DML bandwidth and pstate decisions.

Swizzle conversion asserts only for some invalid Addr3 modes and falls back for unsupported GFX9 modes. Unsupported tiling may therefore produce conservative but not necessarily hardware-accurate DML inputs.

Audio fields dereference `stream->audio_info.modes`; if that pointer is not valid for a stream, output mapping can fail.

## Test/Build Signals

Build signals include successful compilation with the DML2.1 internal type set and DC driver structs. Runtime validation should cover DCN 4.01 and 4.2 project selection, native and external SOC/IP initialization, streams with no planes, DSC timing padding, DRR/Freesync combinations, 4:2:0/10bpc/64bpp/8bpp/RGBE formats, Addr3 and GFX9 swizzles, TDLUT-enabled planes, forced pstate policies, watermark copyout, and pstate type assignment for all DML pstate methods.

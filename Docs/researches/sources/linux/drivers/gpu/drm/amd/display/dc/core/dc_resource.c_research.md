# Research: sources/linux/drivers/gpu/drm/amd/display/dc/core/dc_resource.c

## Purpose

`dc_resource.c` is the central AMD DC resource-management implementation for display hardware capabilities, resource-pool creation, pipe topology, clock/link/audio allocation, scaler parameter construction, validation, info-frame generation, and integration callbacks for DML2/SubVP. It translates ASIC identity and requested display state into a populated `resource_context` that validation and hardware programming can consume.

## Important APIs and Data Structures

- ASIC/pool setup: `resource_parse_asic_id`, `dc_create_resource_pool`, `dc_destroy_resource_pool`, and `resource_construct`.
- Clock and timing sharing: `resource_reference_clock_source`, `resource_unreference_clock_source`, `resource_get_clock_source_reference`, `resource_are_vblanks_synchronizable`, `resource_are_streams_timing_synchronizable`, `resource_find_used_clk_src_for_sharing`, `dc_resource_find_first_free_pll`, and `resource_map_clock_resources`.
- Scaler/topology helpers: `resource_build_scaling_params`, `resource_build_scaling_params_for_context`, `resource_can_pipe_disable_cursor`, `resource_get_otg_master_for_stream`, `resource_get_opp_heads_for_otg_master`, `resource_get_dpp_pipes_for_opp_head`, `resource_get_dpp_pipes_for_plane`, `resource_get_mpc_slice_index/count`, `resource_get_odm_slice_index/count`, and ODM slice rectangle helpers.
- Pipe allocation/mutation: `resource_add_otg_master_for_stream_output`, `resource_remove_otg_master_for_stream_output`, `resource_append_dpp_pipes_for_plane_composition`, `resource_remove_dpp_pipes_for_plane_composition`, `resource_update_pipes_for_stream_with_slice_count`, and `resource_update_pipes_for_plane_with_slice_count`.
- Validation: `resource_map_pool_resources`, `dc_validate_with_context`, `dc_validate_global_state`, `dc_validate_stream`, and `dc_validate_plane`.
- Protocol/output helpers: `resource_build_info_frame`, `resource_build_bit_depth_reduction_params`, `get_audio_check`, `get_temp_dp_link_res`, `get_link_hwss`, `pipe_need_reprogram`, and sync-context reset/check helpers.
- DML2 integration: `resource_init_common_dml2_callbacks` registers resource, state, SubVP, and flickerless-refresh callbacks.
- Major structures include `struct resource_pool`, `struct resource_context`, `struct pipe_ctx`, `struct dc_state`, `struct dc_stream_state`, `struct dc_plane_state`, `struct dc_validation_set`, `struct encoder_info_frame`, `struct link_resource`, and ASIC-specific resource function tables.

## Control Flow

ASIC setup begins with `resource_parse_asic_id`, which maps GPU family/revision macros to a `dce_version`. `dc_create_resource_pool` dispatches to the corresponding DCE/DCN resource-pool constructor and seeds reference clocks from BIOS firmware info. `resource_construct` then creates common pool members such as audio endpoints, stream encoders, HPO DP encoders, 3DLUT/transfer objects, virtual encoders, and HW sequencer state through ASIC-specific create functions.

Scaler construction starts from a `pipe_ctx`. The code maps plane clip/destination rectangles from stream-source space into active timing, intersects them with MPC and ODM slices, computes recout, scaling ratios, taps, line-buffer depth, viewports, and initial phases. If SPL is enabled under FP builds, SPL translation/calculation replaces the legacy path. Visual-confirm offsets, 3D formats, rotation/mirroring, chroma subsampling, and phantom planes are special cases.

Pipe topology is modeled with `top_pipe`/`bottom_pipe` for MPC blending and `prev_odm_pipe`/`next_odm_pipe` for ODM slices. Helpers classify pipes as OTG masters, OPP heads, DPP pipes, or free pipes; collect OPP/DPP chains; compute slice counts and indexes; and log topology snapshots into `dc->debug_data`. Adding a plane either attaches it to existing OPP heads or allocates secondary DPP pipes. Changing ODM or MPC slice counts acquires/releases pipe chains and then rebuilds scaler/test-pattern parameters.

Stream resource mapping calculates physical pixel clocks, marks seamless-boot candidates, optionally recovers resources from already enabled hardware, otherwise acquires an OTG master pipe, assigns stream encoders, DP/HPO/DIO link encoders, audio, ABM, link settings, and stream-status instance metadata. Removal clears stream/audio/clock/link resource accounting and resets the pipe.

Validation with context compares the existing context against a requested validation set, forms delete/add/unchanged stream lists, removes changed planes, removes deleted streams including phantom-specific cleanup, prioritizes seamless-boot additions, adds new streams and planes, re-adds changed planes, clears SubVP cursor limits, and calls global validation. Global validation invokes ASIC validation hooks, patches unknown tiling state, adjusts DP clock-source assignment, rebuilds scaling parameters, and calls bandwidth validation.

Info-frame generation clears all packets, then fills HDMI AVI/vendor/HF-VSIF/VTEM/SPD/HDR packets or DP VSC/SPD/HDR/adaptive-sync packets depending on signal type. AVI construction derives colorimetry, quantization, aspect/content type, VIC/RID/FR fields, borders, checksum, and HDMI info-frame version.

## Dependencies

This file includes a broad set of DC core and hardware headers: `resource.h`, IRQ, link/stream encoders, OPP, timing generator, transform, DCCG, DCHUBBUB, DPP, core/set-mode types, virtual encoders, DPCD, link encoder config, link service, clock manager, stream/state privates, link HWSS variants, and every supported DCE/DCN resource header. FP builds also depend on SPL/DML2 and DCN DSC helpers. Runtime behavior is table-driven through `resource_pool->funcs`, `dc->hwss`, `dc->link_srv`, BIOS callbacks, encoder callbacks, timing-generator callbacks, DPP/XFM scaler callbacks, MPC state reads, and DM service logging/allocation.

## Integration Points

`dc_state.c` calls this file when streams and planes are added or removed from a state. `dc_stream.c` depends on resource context pipe mappings for cursor, writeback, metadata, vblank, and scanout operations. ASIC-specific resource files supply the create/validate/acquire/release functions used here. Link services supply DP bandwidth, tunnel, and encoding decisions. DML2 receives callbacks into this file for scaling, topology, phantom resources, slice manipulation, stream lookup, mcache allocation, and flickerless vtotal limits.

## Risks

- Pipe topology mutation is complex and pointer-heavy; stale `top_pipe`, `bottom_pipe`, `prev_odm_pipe`, or `next_odm_pipe` links can corrupt later validation/programming.
- Many paths rely on ASIC function-table callbacks being present and semantically compatible; missing callbacks often assert or return generic resource failures.
- Resource accounting for stream encoders, HPO/DIO link encoders, audio, and clock sources uses manual refcounts/booleans, making leak, double-release, or wrong-link assignment possible.
- `dc_validate_with_context` mutates the provided context while validating; failure paths rely on caller policy and may leave a partially transformed candidate state.
- Scaler calculations combine fixed-point math, integer rounding, rotation, 3D, ODM, MPC, visual confirm, and chroma-subsampling cases, which creates high regression risk for edge geometries.
- Seamless boot attempts to reuse hardware-enabled resources and can silently fall back if recovery fails.
- Info-frame generation embeds HDMI/DP protocol details; color-space, version, checksum, and adaptive-sync line-number regressions can be display-specific.
- Some helper names retain misspellings such as `recource_*`; renaming would require header/user coordination.

## Test and Build Signals

Build coverage should include multiple ASIC generations, with and without `CONFIG_DRM_AMD_DC_FP`, SPL, DML2, DSC, HPO DP, and unified link-encoder assignment. Runtime validation should exercise hotplug and modeset, DP/HDMI/DVI/virtual signals, MST/HPO DP, audio allocation, ABM on embedded panels, seamless boot, MPO plane composition, ODM combine/split, MPC combine/split, SubVP phantom paths, cursor visual confirm, DSC timing padding, info-frame output, link-resource temporary allocation, and bandwidth validation. Common failure signals are `DC_NO_CONTROLLER_RESOURCE`, `DC_NO_STREAM_ENC_RESOURCE`, `DC_NO_LINK_ENC_RESOURCE`, `DC_NO_CLOCK_SOURCE_RESOURCE`, `DC_FAIL_SCALING`, `DC_FAIL_DP_LINK_BANDWIDTH`, validation warnings, topology-log mismatches, display blanking on reprogram, audio loss, and protocol analyzer differences in info frames.

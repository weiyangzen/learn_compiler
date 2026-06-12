# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dce110/dce110_hwseq.h

## Purpose

This header declares the public DCE 11.0 hardware sequencer entry points that other HWSS generations and DC init tables can reuse. It exposes the constructor plus selected context, stream, link, panel, bandwidth, audio, backlight, and FBC helpers implemented in `dce110_hwseq.c`.

## Important APIs and Data Structures

- `dce110_hw_sequencer_construct(struct dc *dc)` installs the DCE 11.0 function tables into a `struct dc`.
- Context APIs: `dce110_apply_ctx_to_hw()` and `dce110_apply_single_controller_ctx_to_hw()`.
- Stream APIs: `dce110_enable_stream()`, `dce110_disable_stream()`, `dce110_unblank_stream()`, `dce110_blank_stream()`, `dce110_update_info_frame()`, and `dce110_set_avmute()`.
- Audio APIs: `dce110_enable_audio_stream()`, `dce110_disable_audio_stream()`, `build_audio_output()`, `translate_to_dto_source()`, and `populate_audio_dp_link_info()`.
- eDP and panel APIs: `dce110_edp_power_control()`, `dce110_edp_backlight_control()`, `dce110_edp_wait_for_hpd_ready()`, `dce110_set_backlight_level()`, `dce110_set_abm_immediate_disable()`, and `dce110_set_pipe()`.
- Link output APIs: `dce110_disable_link_output()`, `dce110_enable_lvds_link_output()`, `dce110_enable_tmds_link_output()`, and `dce110_enable_dp_link_output()`.
- Bandwidth and power APIs: `dce110_power_down()`, `dce110_set_safe_displaymarks()`, `dce110_prepare_bandwidth()`, and `dce110_optimize_bandwidth()`.
- FBC API: `enable_fbc()`.
- Types referenced by prototypes include `struct dc`, `struct dc_state`, `struct pipe_ctx`, `struct dc_link`, `struct link_resource`, `struct dc_link_settings`, `struct resource_context`, `struct resource_pool`, `struct audio_output`, `struct audio_dp_link_info`, `struct set_backlight_level_params`, and enums for status, signal type, clock source, color depth, controller ID, and audio DTO source.

## Control Flow

The header itself has no executable flow. Its control significance is that it defines which DCE 11.0 implementation details are intentionally reusable outside `dce110_hwseq.c`. Higher-level resource or init code can call the constructor, while later ASIC generations can import individual DCE 11.0 functions into their own function tables.

## Dependencies

- Includes `core_types.h` for DC core structs and enums used in the declarations.
- Includes `hw_sequencer_private.h` for private sequencer types and function table context.
- Forward-declares `struct dc`, `struct dc_state`, and `struct dm_pp_display_configuration` to reduce direct include coupling.

## Integration Points

- Included by DCE variant sequencers such as DCE 6.0, 8.0, 11.2, and 12.0 so they can call `dce110_hw_sequencer_construct()` and reuse exported helpers.
- Included by DCN init/HWSS files that reuse legacy DCE sequencing functions for context apply, stream enable, or backlight operations.
- Provides link/panel/audio helper declarations that let other modules compose DCE-compatible function tables without duplicating the full implementation.

## Risks

- Any prototype change must match both `dce110_hwseq.c` and all downstream users; function pointer callback signatures are especially sensitive.
- The header exposes low-level sequencing helpers, so callers can bypass constructor-installed function tables if they call functions directly. That makes semantic changes to exported helpers broader than the DCE 11.0 resource path.
- The include guard comment and structure are simple, but stale declarations would cause compile or link failures quickly because many generation-specific files depend on this header.

## Test and Build Signals

- Build signals include successful compilation of DCE and DCN HWSS files that include this header and successful linking of all declared functions.
- API compatibility is checked indirectly through function table initializers and direct calls in other HWSS/resource files.
- Runtime validation belongs to the corresponding implementation paths in `dce110_hwseq.c`, especially mode set, stream enable/disable, eDP panel control, and audio setup.

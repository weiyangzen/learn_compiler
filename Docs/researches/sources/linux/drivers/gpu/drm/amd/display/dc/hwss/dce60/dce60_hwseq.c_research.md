# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dce60/dce60_hwseq.c

## Purpose

This file adapts the DCE 11.0 hardware sequencer base for DCE 6.0 hardware. It overrides surface application and locking behavior to account for older display hardware without bottom-pipe blending support, while reusing much of the base DCE 11.0 stream/link/panel machinery and DCE 10.0 power/bandwidth helpers.

## Important APIs and Data Structures

- `dce60_hw_sequencer_construct(struct dc *dc)` installs the DCE 11.0 base sequencer and then overrides callbacks for DCE 6.0.
- `dce60_apply_ctx_for_surface()` is the DCE 6.0 plane/surface commit path.
- `dce60_program_front_end_for_pipe()` programs FE clock, CSC, gamut remap, scaler, memory input surface config, VM PTE settings, transfer functions, and logging for one pipe.
- `dce60_program_surface_visibility()` blanks or unblanks the CRTC directly instead of using a blender mode.
- `dce60_program_scaler()` programs pixel storage depth, overscan blank color, and scaler data.
- `dce60_should_enable_fbc()` and `dce60_enable_fbc()` implement DCE 6.0 FBC eligibility and programming.
- `dce60_set_default_colors()` and `dce60_get_surface_visual_confirm_color()` support color defaults and visual-confirm colors.
- Key structures include `struct dc`, `struct dc_state`, `struct resource_context`, `struct pipe_ctx`, `struct mem_input`, `struct dc_plane_state`, `struct transform`, `struct dce_hwseq`, `struct compressor`, `struct compr_addr_and_pitch_params`, `struct default_adjustment`, `struct xfm_grph_csc_adjustment`, `struct out_csc_color_matrix`, and `struct tg_color`.

## Control Flow

Construction calls `dce110_hw_sequencer_construct()` first. It then replaces display power gating with `dce100_enable_display_power_gating`, surface application with `dce60_apply_ctx_for_surface`, cursor and pipe locks with `dce60_pipe_control_lock`, bandwidth callbacks with DCE 10.0 helpers, and surface DCC/tiling clearing with `dce100_reset_surface_dcc_and_tiling`.

During a surface update, `dce60_apply_ctx_for_surface()` returns early if there are no planes, disables FBC if present, iterates resource pipes for the target stream, allocates memory input before front-end programming, calls `dce60_program_front_end_for_pipe()`, updates the plane address through `dc->hwss.update_plane_addr`, and then calls `dce60_program_surface_visibility()`. After all matching pipes are programmed, it attempts to re-enable FBC.

The front-end program path enables FE clock, programs default colors and optional output CSC adjustment, applies gamut remap when requested, sets alpha based on `bottom_pipe`, programs scaler state, programs memory input surface config and optional blanking, programs GPU VM PTE state when enabled, then applies input and output transfer functions based on plane update flags.

The visibility path is intentionally simpler than DCE 11.0. Because DCE 6.0 has no bottom pipe and no blender hardware in this model, visibility maps directly to TG blanking: invisible planes blank the target, visible planes unblank it.

FBC enablement checks that FBC memory exists, there is exactly one stream, the selected pipe is not the underlay pipe, the stream is eDP, PSR is disabled, a plane exists, and the tiling mode is not linear. If eligible, it programs compressed surface address/pitch and invalidation triggers before enabling FBC.

## Dependencies

- Includes DCE 6.0 register headers `dce/dce_6_0_d.h` and `dce/dce_6_0_sh_mask.h`, though this file primarily uses hardware block callbacks rather than direct register writes.
- Reuses DCE shared helpers from `dce/dce_hwseq.h`, DCE 11.0 declarations from `dce110/dce110_hwseq.h`, and DCE 10.0 helpers from `dce100/dce100_hwseq.h`.
- Depends on memory input, transform, timing generator, compressor, and HWSS function tables populated elsewhere in the resource pool.
- Uses DC logging/assertion macros and state structures from `dm_services.h`, `dc.h`, and `core_types.h`.

## Integration Points

- DCE 6.0 resource construction calls `dce60_hw_sequencer_construct()`.
- The overridden `apply_ctx_for_surface` integrates with the common commit path installed by the DCE 11.0 base.
- Power gating and bandwidth behavior integrate through DCE 10.0 helper functions rather than local implementations.
- `dce60_pipe_control_lock` is installed for both pipe and cursor locking, so lock semantics come from shared DCE code.
- FBC integrates with `dc->fbc_compressor` and shares the same broad policy as DCE 11.0 but omits the later Replay exclusion.

## Risks

- DCE 6.0 lacks the DCE 11.0 blender behavior, so applying generic visibility or blending assumptions would be wrong for this file.
- `dce60_program_scaler()` does not guard against a null `transform_set_pixel_storage_depth` callback, unlike the DCE 11.0 equivalent. Resource construction must provide a valid transform implementation.
- The FBC policy does not check Replay state, unlike the DCE 11.0 path. That may be intentional for DCE 6.0 capabilities but is a behavioral difference.
- The surface path assumes `pipe_ctx->plane_state`, `plane_res.mi`, `plane_res.xfm`, and `stream_res.tg` are present for matching stream pipes.
- `mi->funcs->set_blank(mi, pipe_ctx->plane_state->visible)` passes the visible flag directly to a callback named `set_blank`; preserving existing semantics matters before changing this path.

## Test and Build Signals

- Build coverage should include `dce60_hwseq.o` and catch missing DCE 6.0 register headers or DCE 10.0/DCE shared helper prototypes.
- Runtime validation should focus on DCE 6.0 modesets, plane updates, scaler programming, cursor locking, FBC enable/disable on single eDP, and blank/unblank behavior.
- Visual-confirm modes are useful for checking pipe-specific surface programming colors.
- Failure signals include black screens after plane updates, incorrect blanking due to missing blender behavior, FBC corruption, and crashes in missing hardware block callbacks.

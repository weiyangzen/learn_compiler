# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dce110/dce110_hwseq.c

## Purpose

This file is the main DCE 11.0 hardware sequencer implementation for AMD DC. It wires the public `dc->hwss` operation table and the private `dc->hwseq->funcs` table, then implements the DCE-era sequencing needed to initialize display hardware, apply a display context, program streams, update planes, manage audio, handle eDP panel power/backlight, control link outputs, set bandwidth watermarks, and enable frame buffer compression.

It also serves as a compatibility base for several newer and older sequencer variants in this work item. DCE 6.0, 8.0, 11.2, and 12.0 constructors call `dce110_hw_sequencer_construct()` and selectively replace callbacks.

## Important APIs and Data Structures

- `dce110_hw_sequencer_construct(struct dc *dc)` installs `dce110_funcs` into `dc->hwss` and `dce110_private_funcs` into `dc->hwseq->funcs`.
- `dce110_apply_ctx_to_hw()` is the primary context-commit path. It resets removed or reprogrammed streams, disables power gating on new pipes, sets audio DTOs, applies controller programming, and re-enables FBC.
- `dce110_apply_single_controller_ctx_to_hw()` programs one stream controller: audio output, OPP format and expansion, stream timing, DRR/static screen state, DIG-to-OTG routing, DSC enablement for special eDP cases, and DPMS-on.
- Stream and link entry points include `dce110_enable_stream()`, `dce110_disable_stream()`, `dce110_unblank_stream()`, `dce110_blank_stream()`, `dce110_enable_dp_link_output()`, `dce110_disable_link_output()`, `dce110_enable_lvds_link_output()`, and `dce110_enable_tmds_link_output()`.
- eDP and panel operations include `dce110_edp_power_control()`, `dce110_edp_backlight_control()`, `dce110_edp_wait_for_hpd_ready()`, `dce110_set_backlight_level()`, `dce110_set_abm_immediate_disable()`, and `dce110_set_pipe()`.
- Audio helpers include `translate_to_dto_source()`, `populate_audio_dp_link_info()`, `build_audio_output()`, `dce110_enable_audio_stream()`, and `dce110_disable_audio_stream()`.
- Plane update helpers include `dce110_apply_ctx_for_surface()`, `dce110_program_front_end_for_pipe()`, `update_plane_addr()`, `dce110_update_pending_status()`, `program_surface_visibility()`, and cursor programming helpers.
- `dce110_hw_seq_reg_offsets` and `reg_offsets[]` provide CRTC register offset calculation for DCE 11.0 register macros.
- Core DC data structures used throughout include `struct dc`, `struct dc_state`, `struct pipe_ctx`, `struct dc_stream_state`, `struct dc_link`, `struct dce_hwseq`, `struct resource_context`, `struct resource_pool`, `struct timing_generator`, `struct stream_encoder`, `struct link_encoder`, `struct mem_input`, `struct transform`, `struct input_pixel_processor`, `struct audio`, `struct abm`, `struct panel_cntl`, and `struct compressor`.

## Control Flow

Initialization starts with `dce110_hw_sequencer_construct()`, after which higher-level DC code calls `dc->hwss.init_hw`. `dce110_init_hw()` resets transforms, initializes and disables pipe power gating, powers clock gating paths, initializes link encoders, blanks timing generators, initializes audio blocks, restores panel controller/backlight state, initializes ABM, checks DMCU state, and powers up FBC.

Context commits flow through `dce110_apply_ctx_to_hw()`. The function first resets sync state if enabled, calls `reset_hw_ctx_wrap()` to disable removed or changed streams, exits early for an empty target set, marks BIOS scratch critical state, disables pipe power gating where needed, disables FBC, programs audio DTO selection, handles HPO ownership changes when supported, and then applies each new or reprogrammed root pipe through `dce110_apply_single_controller_ctx_to_hw()`. After optional OTG frame sync workaround and FBC re-enable, it clears BIOS critical state.

Per-controller programming builds and configures audio when an audio endpoint exists, applies OPP formatting and dynamic expansion, optionally programs timing before DPMS, configures DRR and static-screen triggers, connects the stream encoder to OTG, enables DSC early for selected eDP/smartmux cases, sets DPMS on unless requested off, and clears PSR/Replay flags for non-phantom streams.

Plane programming is driven by `dce110_apply_ctx_for_surface()`. It disables FBC, iterates pipes for the target stream, allocates memory input, calls `dce110_program_front_end_for_pipe()` to set FE clock, default CSC, gamut remap, scaler, surface config, VM PTE state, and transfer functions, updates the plane address, programs blender/CRTC surface visibility, and finally re-enables FBC.

Link and stream sequencing is split. `dce110_enable_stream()` sets up the stream encoder through link HWSS, sends infoframes, sets early-control based on active width and lane count, and enables an external encoder if present. `dce110_disable_stream()` stops HDMI/DP info packets, disables audio, resets the stream encoder, disables DP clocks or symbol clocks, and disables external encoders. DP link enablement may wait for eDP HPD, switch active pipes to the DP DTO clock source, initialize external encoders, notify link-rate changes, lock the PHY through DMCU, delegate the actual link output to link HWSS, update PHY state, and record DP trace state.

## Dependencies

- Internal DC headers: `dc.h`, `core_types.h`, `core_status.h`, `resource.h`, `dm_helpers.h`, `dc_state_priv.h`, `dc_dp_types.h`, `dpcd_defs.h`.
- DCE and DCN helpers: `dce/dce_hwseq.h`, `dce100/dce100_hwseq.h`, `dcn10/dcn10_hwseq.h`, `dce110/dce110_timing_generator.h`, `dce110/dce110_compressor.h`.
- Hardware block interfaces: timing generator, memory input, OPP, IPP, transform, stream/link encoders, DCCG, clock source, clock manager, ABM, audio, panel controller, DSC, link HWSS/service, and link encoder config.
- BIOS and firmware services: `dc_bios`, BIOS parser helper, `atomfirmware.h`, transmitter control, display power gating, external encoder control, DAC load detection, LVTMA command table calls, and scratch state writes.
- Register access: DCE 11.0 register headers, `reg_helper.h`, `dm_read_reg()`, `dm_write_reg()`, and field get/set macros.
- Timing and logging services: `msleep()`, timestamp helpers, DC logging macros, assertions, and debugger breakpoints.

## Integration Points

- Resource constructors for DCE 11.0 install this sequencer, while many DCN init tables also reuse specific exported DCE 11.0 functions such as `dce110_apply_ctx_to_hw()`, `dce110_enable_stream()`, and `dce110_set_backlight_level()`.
- DCE 6.0, 8.0, 11.2, and 12.0 sequencers call this constructor and override selected function pointers for ASIC-specific behavior.
- The `hw_sequencer_funcs` table is consumed by high-level DC commit, link, stream, cursor, bandwidth, and panel code through `dc->hwss`.
- The `hwseq_private_funcs` table is consumed by lower-level DCE/DCN HWSS internals through `dc->hwseq->funcs`.
- Link programming delegates the signal-specific hardware sequence to `get_link_hwss()` and link service methods, so this file coordinates rather than fully owns DP/HDMI/eDP link training.
- Audio programming bridges DC stream timing and link parameters into audio block callbacks and DCCG DTO programming.
- FBC depends on `dc->fbc_compressor`, GPU-visible FBC memory in `dc->ctx->fbc_gpu_addr`, and pipe/stream properties such as single-display eDP, no PSR/Replay, and non-linear tiling.

## Risks

- Hardware sequencing is order-sensitive. Moving blanking, power gating, clock programming, stream encoder routing, or DPMS calls can produce hangs, black screens, or unstable links.
- Several paths assume non-null hardware block function tables after earlier resource construction. Incorrect resource population can crash in callbacks such as TG, MI, XFM, OPP, audio, ABM, or link encoder methods.
- eDP power and backlight timing uses multiple panel and DPCD timing constraints. Regressions can cause visible flashes, panel power violations, or resume failures.
- `dce110_enable_display_power_gating()` maps underlay controller IDs specially and skips some register writes for higher IDs. ASIC-specific controller numbering mistakes would hit BIOS tables or registers incorrectly.
- The FBC enable path is tightly constrained. Enabling it with PSR/Replay, multiple streams, missing FBC memory, or linear tiling is intentionally blocked.
- Audio DTO selection is topology-sensitive and has comments documenting past DP audio lag. Simplifying it risks HDMI/DP audio timing regressions.
- Some code paths contain compatibility workarounds for HPO DP, seamless boot, smartmux, DSC, external encoders, and DMCU PHY locking; these are integration-sensitive even when they appear peripheral.

## Test and Build Signals

- Build coverage should include `drivers/gpu/drm/amd/display/dc/hwss/dce110/dce110_hwseq.o` through the AMD DC HWSS make rules.
- Compile-time signals include missing prototypes, incompatible function pointer signatures in `struct hw_sequencer_funcs` or `struct hwseq_private_funcs`, undefined register symbols, and missing hardware block callbacks.
- Runtime signals are mode set success, DP/HDMI/eDP hotplug and link enable/disable, suspend/resume, fast boot/seamless boot, eDP panel power and backlight behavior, audio enablement, cursor updates, plane flips, FBC activation, and watermark programming.
- Debug signals include DC logs for surface programming, GSL synchronization, eDP power/backlight transitions, link training traces, BIOS command failures, `BREAK_TO_DEBUGGER()` paths, and blanking timeouts.
- Because this is kernel display hardware code, meaningful validation requires both build testing and hardware smoke tests across DCE-era DP, HDMI, LVDS/eDP, audio, and suspend/resume scenarios.

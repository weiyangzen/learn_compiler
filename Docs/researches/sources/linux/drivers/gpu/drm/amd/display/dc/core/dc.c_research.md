# Research: sources/linux/drivers/gpu/drm/amd/display/dc/core/dc.c

## Purpose

`dc.c` is the central implementation file for AMD Display Core lifecycle, stream commits, plane updates, power-state handling, interrupt wrappers, DMUB command plumbing, and display-debug state capture. Its own overview comment frames Display Core as the OS-agnostic part of the amdgpu DC driver: it owns `struct dc`, maintains `struct dc_state`, validates stream/plane configurations, and programs hardware through resource and HW sequencer callbacks.

The file covers two broad surfaces:

- Driver-facing public APIs such as `dc_create`, `dc_destroy`, `dc_hardware_init`, `dc_commit_streams`, `dc_update_planes_and_stream`, CRC helpers, power/idle controls, DMUB messaging helpers, and diagnostic capture.
- Private orchestration helpers for link construction, stream topology validation, minimal transition contexts, update classification, fast/full plane programming, and context swapping.

## Important APIs and Data Structures

The main public object is `struct dc`. This file allocates it in `dc_create`, fills its context, resource pool, link list, clock manager, capabilities, current state, and build/version fields, and tears the same graph down in `dc_destroy` through `dc_destruct`.

Important state objects are `struct dc_state`, `struct dc_stream_state`, `struct dc_plane_state`, `struct resource_context`, and `struct pipe_ctx`. `dc_commit_streams` creates a copy/validation context and eventually replaces `dc->current_state`; plane update paths either update `dc->current_state` directly for fast/medium updates or allocate a new `dc_state` for full updates.

Update classification is represented by `struct surface_update_descriptor`, `enum surface_update_type`, `enum dc_lock_descriptor`, `union surface_update_flags`, and `union stream_update_flags`. `elevate_update_type`, `get_plane_info_update_type`, `get_scaling_info_update_type`, `det_surface_update`, and `dc_check_update_surfaces_for_stream` turn a requested surface/stream change into fast, medium, or full programming requirements plus lock scope.

The file also defines `struct pipe_split_policy_backup` to temporarily disable pipe-splitting/power-saving topology policies while building minimal transition states. The newer staged update wrapper uses `enum update_v3_flow` and `struct dc_update_scratch_space` to split update handling into `init`, `prepare`, `execute`, and `cleanup`.

Other notable APIs include:

- Stream programming helpers: `dc_stream_adjust_vmin_vmax`, `dc_stream_configure_crc`, `dc_stream_get_crc`, `dc_stream_set_dyn_expansion`, `dc_stream_set_dither_option`, `dc_stream_set_gamut_remap`, `dc_stream_program_csc_matrix`, and `dc_stream_set_static_screen_params`.
- Commit entry points: `dc_commit_streams`, `dc_commit_updates_for_stream`, `dc_update_planes_and_stream`, and the staged `dc_update_planes_and_stream_*` helpers.
- Power and idle helpers: `dc_power_down_on_boot`, `dc_set_power_state`, `dc_resume`, `dc_set_psr_allow_active`, `dc_set_replay_allow_active`, `dc_allow_idle_optimizations_internal`, `dc_exit_ips_for_hw_access_internal`, memory-clock lock/unlock, and `dc_enable_dcmode_clk_limit`.
- DMUB/DPIA helpers: `dc_is_dmub_outbox_supported`, `dc_enable_dmub_outbox`, `dc_process_dmub_aux_transfer_async`, `dc_process_dmub_set_config_async`, `dc_process_dmub_set_mst_slots`, `dc_process_dmub_dpia_set_tps_notification`, `dc_process_dmub_dpia_hpd_int_enable`, dirty-rect update helpers, and OLED smart-power commands.
- Diagnostics: `dc_capture_register_software_state`, `dc_get_underflow_debug_data_for_otg`, `dc_get_power_feature_status`, `dc_get_qos_info`, and visual-confirm helpers.

## Control Flow

Construction starts in `dc_create`. For virtual hardware, it only constructs a context and sets minimal caps. For real hardware, `dc_construct` allocates VM/bandwidth parameter storage, creates `dc_context`, BIOS parser, GPIO service, resource pool, clock manager, links, optional extra link encoders for USB4 DPIA, and the initial `dc_state`. `dc_hardware_init` detects eDP presence, initializes hardware through `dc->hwss.init_hw`, and informs DMUB that DC is in D0.

Stream topology changes enter through `dc_commit_streams`. The function rejects no-op stream sets, revalidates non-virtual streams, builds validation sets from existing stream statuses, handles ODM 2:1 exit with a minimal transition when needed, creates a current-state copy, validates with `dc_validate_with_context`, optionally assigns link encoders, inserts a minimal transition if the HWSS reports the topology transition is non-seamless, and calls `dc_commit_state_no_check`. The no-check commit path disables idle optimizations, exits VBIOS mode when required, prepares bandwidth, locks SubVP/DMUB/interdependent update domains, disables dangling planes, applies the context to hardware, programs front-end resources, optimizes bandwidth, updates stream masks, clears flags, and swaps `dc->current_state`.

Plane and stream updates enter through `dc_update_planes_and_stream` or `dc_commit_updates_for_stream`. `dc_update_planes_and_stream_init` chooses the staged v3 path for DCN 4.01, DCN 3.2, and DCN 3.21, otherwise v2. Both paths rely on `update_planes_and_stream_state` to classify updates, copy incoming stream and plane fields into state objects, allocate/validate a new context for full updates, and update seamless-boot flags. Fast-only changes can go through `commit_planes_for_stream_fast`, which builds DMUB dirty-rect commands and HWSS fast sequences. Broader updates go through `commit_planes_for_stream`, which handles bandwidth preparation, global/pipe locks, DSC locks, dirty rectangles, stream update side effects, front-end programming, SubVP phantom streams, manual triggers, and stream-mask notifications.

Minimal transition flow is used when MPO, MPC split, dynamic ODM, or SubVP topology changes could be unsafe to program directly. `create_minimal_transition_state` copies a base context, temporarily sets minimal split policies, validates bandwidth, and forces vsync flips. `commit_minimal_transition_state`, `commit_minimal_transition_based_on_new_context`, and `commit_minimal_transition_based_on_current_context` apply intermediate contexts so the current and final topologies can transition more safely. The staged v3 flow encodes the selected route in `UPDATE_V3_FLOW_*` and may loop cleanup back into another prepare/execute pass to apply a final context after an intermediate one.

Power and firmware control generally begins by calling `dc_exit_ips_for_hw_access` to leave idle power states before touching hardware. Power-state changes reconstruct/destruct `dc_state` or initialize hardware depending on D0/D3/default states. DMUB helper functions build `union dmub_rb_cmd` packets, fill command-specific payloads, and call `dc_wake_and_execute_dmub_cmd` with the appropriate wait type.

## Dependencies

The file includes the Display Core public/private headers (`dc.h`, `core_status.h`, `core_types.h`, `dc_state.h`, `dc_state_priv.h`, `dc_plane.h`, `dc_plane_priv.h`, `dc_stream_priv.h`) plus resource, BIOS, GPIO, clock, IRQ, DMCU/DMUB, link, DSC, VM, transform, DPP/HUBP/timing-generator, and HW sequencer headers. The observed dependencies are callback-heavy: `dc->hwss`, `dc->hwseq->funcs`, `dc->res_pool->funcs`, `dc->link_srv`, timing-generator function tables, OPP/HUBP/ABM function tables, clock-manager function tables, and DMUB service helpers do most hardware-specific work.

Compile-time feature guards gate secure display CRC forwarding, floating-point DML2/SOC translator support, and DCN 4.2 color-management histogram fast updates. The file also depends on kernel-style allocation, logging, assertion, and utility macros such as `kzalloc_obj`, `kmalloc_obj`, `kfree`, `memcpy`, `memset`, `ASSERT`, `BREAK_TO_DEBUGGER`, `DC_LOG_*`, and `dm_error`.

## Integration Points

The primary upstream integration point is the amdgpu display manager, which calls the public `dc_*` APIs to construct DC, validate and commit streams, update planes, control power, query properties, and route interrupts. The resource layer integrates through `dc_create_resource_pool`, bandwidth validation, pipe allocation, scaling parameter builds, and hardware capability structures. The HWSS/HWSEQ layers integrate through callback tables for locks, bandwidth programming, front-end programming, pipe updates, timing sync, SubVP, cursor offload, visual confirm, CRC, and power management.

Link integration is concentrated through `dc->link_srv`: physical and virtual link creation/destruction, DPMS, DSC config updates, MST payload updates, DP test patterns, eDP panel power, PSR/Replay allow-active changes, DPIA handling, and trace sequencing. Firmware integration is split between DMUB commands and older DMCU paths, with DMUB used for dirty rectangles, AUX, DPIA config, OLED smart power, diagnostic logging, outbox notification, stream-mask notification, cursor offload, and secure-display forwarding when available.

State integration is delicate because `dc_state`, stream objects, and plane objects are reference-counted/shared across contexts. The minimal-transition helpers explicitly back up and restore stream/plane state because validating a new context mutates objects also referenced by the current context.

## Risks

The highest-risk area is context lifetime and shared object mutation. Several paths copy or restore stream/plane state, retain/release `dc_state`, then swap `dc->current_state`; mistakes can leave current and new contexts pointing at mismatched plane data or release a state still visible to interrupt handlers.

Update classification is another risk. Under-classifying a change as fast/medium can skip bandwidth validation, global locks, or front-end reprogramming. Over-classifying can cause unnecessary full updates and visible latency. Sensitive triggers include format/bpp/DCC/tiling/scaling changes, TMZ address changes, SDR white level, 3DLUT host loading, stream DPMS, DSC, MST bandwidth, cursor requirements, and deferred minimal transitions.

Topology transitions are hardware-sensitive. MPO plane additions/removals, SubVP phantom pipes, ODM combines, MPC splits, and dynamic ODM policies require intermediate minimal states to avoid underflow, corruption, or hangs. The code has many safeguards, but it also has multiple paths that intentionally defer final topology transitions after fast flips.

Locking order matters. The file mixes SubVP pipe-control locks, DMUB hardware locks, interdependent update locks, per-pipe locks, DSC double-buffer locks, and timing waits. A new caller or changed update type can create race windows around plane address programming, front-end changes, and phantom pipe setup.

Firmware command construction is version-sensitive. Dirty-rect commands depend on PSR/Replay/ABM conditions and frame update command version; DPIA commands depend on DDC/DPIA instance mapping; smart OLED commands require panel and OTG instances. Invalid command fields may silently break firmware coordination.

`dc_capture_register_software_state` is diagnostic rather than direct hardware readback. Some fields are inferred from software state and defaults, so consumers must not treat every captured field as an exact register mirror.

## Test and Build Signals

The file has no local standalone tests. Useful build signals are successful compilation of the amdgpu DC objects under relevant configuration combinations, especially with and without `CONFIG_DRM_AMD_DC_FP`, `CONFIG_DRM_AMD_SECURE_DISPLAY`, and `CONFIG_DRM_AMD_DC_DCN4_2`.

Runtime validation signals include successful display bring-up through `dc_create` and `dc_hardware_init`, stream modesets via `dc_commit_streams`, fast flips and full updates via `dc_update_planes_and_stream`, MST/DSC/DPMS updates, PSR/Replay dirty-rect behavior, SubVP/ODM/MPO transitions without underflow, suspend/resume through `dc_set_power_state` and `dc_resume`, and absence of `ASSERT`, `BREAK_TO_DEBUGGER`, `DC_LOG_ERROR`, or underflow debug events.

The file contains explicit tracing/logging hooks useful during validation: `DC_LOG_DC` around initialization and commits, clock tracing via `context_clock_trace`, visual-confirm color updates, stream-mask DMUB notifications, DMUB diagnostic logging, and `dc_capture_register_software_state` for software-side register-state snapshots.

# Research: sources/linux/drivers/gpu/drm/amd/display/dc/core/dc_hw_sequencer.c

## Purpose

`dc_hw_sequencer.c` provides common AMD Display Core hardware sequencing helpers. It converts higher-level display state changes into ordered hardware block operations, supplies color/visual-confirm utilities, waits for outstanding hardware state transitions, and implements generic execution wrappers for timing generator, HUBP, DPP, MPC, OPP, DSC, DCCG, MCIF/DWBC, DMUB, and hubbub operations. The file is not a complete ASIC implementation by itself; it is a shared sequencing layer that calls function tables supplied by the active DC hardware generation.

## Important APIs and Data Structures

- `hwss_build_fast_sequence()` builds a `struct block_sequence` array for fast plane update programming. It emits lock operations, optional DMUB commands, plane address/programming operations, color-management updates, visual-confirm updates, output CSC programming, unlock operations, and final manual triggers.
- `hwss_execute_sequence()` dispatches each `block_sequence[i].func` enum to the matching `hwss_*` wrapper or hardware function-table call.
- `hwss_add_*()` helpers append individual operations to a `struct block_sequence_state` while checking `MAX_HWSS_BLOCK_SEQUENCE_SIZE`.
- `union block_sequence_params` carries the typed parameter payload for each operation. Each wrapper reads only the corresponding payload member.
- `struct pipe_ctx`, `struct dc_state`, `struct dc_stream_state`, and `struct dc_plane_state` are the main state carriers. The file frequently walks `top_pipe`, `bottom_pipe`, `next_odm_pipe`, and `prev_odm_pipe` relationships.
- Color helpers use `struct tg_color`, `enum dc_color_space`, `enum dc_color_space_type`, `black_color_format[]`, and `output_csc_matrix[]`.
- Hardware abstraction objects include `struct timing_generator`, `struct hubp`, `struct dpp`, `struct mpc`, `struct output_pixel_processor`, `struct display_stream_compressor`, `struct dccg`, `struct hubbub`, `struct mcif_wb`, and `struct dwbc`.

## Control Flow

The fast update path starts in `hwss_build_fast_sequence()`. It exits early when the target pipe lacks a plane or stream, then appends operations in a strict order: optional DCC metadata wait, SubVP and DMUB hardware locks, OPTC pipe lock, caller-supplied DMUB commands, per-plane/per-MPC-pipe programming, unlocks, and manual trigger/cursor-offload operations for the final eligible pipe. The nested loops traverse ODM pipes and bottom pipes so that multi-plane and ODM topologies receive per-pipe operations.

Execution is centralized in `hwss_execute_sequence()`. Each block enum is handled by a switch case that calls either a direct `dc->hwss` callback, a DCE HWSEQ callback, a block function-table callback, or a local wrapper such as `hwss_dsc_calculate_and_set_config()`. Unknown operation enums assert.

The file also exposes many explicit appender/wrapper pairs. The appender records the enum and parameter payload; the wrapper performs the actual hardware call, normally after checking the target object and function pointer. Some wrappers mutate local software state too, such as `hubp->power_gated`, `opp->mpcc_disconnect_pending[]`, `dc->optimized_required`, and `stream->adjust.timing_adjust_pending`.

Synchronization helpers wait for pending hardware effects before broader programming. `hwss_wait_for_all_blank_complete()` waits for active non-phantom OPP heads; `hwss_wait_for_odm_update_pending_complete()` waits for ODM double-buffer and OTG disable conditions then rechecks blank completion; `hwss_wait_for_no_pipes_pending()` polls flip-pending state with a 100 ms bound; `hwss_wait_for_outstanding_hw_updates()` waits for pending OTG updates and MPCC disconnects before calling the ODM wait helper.

Visual-confirm helpers derive border colors from pipe role, pixel format, HDR mode, SmartMux version, VABC backlight control, SubVP/MCLK state, cursor state, DCC/MCACHE assignment, tiling, FAMS2 status, and refresh-rate scaling. `set_p_state_switch_method()` derives `pipe_ctx->p_state_type` from DML clock-change support, vactive margin, firmware MCLK switching, SubVP pairing, and FreeSync state.

## Dependencies

The file includes common DC and hardware abstraction headers: `dm_services.h`, `core_types.h`, `timing_generator.h`, `hw_sequencer.h`, `hw_sequencer_private.h`, `resource.h`, `dc_dmub_srv.h`, `dc_state_priv.h`, `opp.h`, `dsc.h`, `dchubbub.h`, `dccg.h`, `abm.h`, `dcn10/dcn10_hubbub.h`, and `dce/dmub_hw_lock_mgr.h`.

It depends heavily on function tables rather than concrete implementations: `dc->hwss`, `dc->hwseq->funcs`, block `->funcs` tables, `resource_is_pipe_type()`, `resource_build_bit_depth_reduction_params()`, SubVP helpers from `dc_state_priv.h`, DMUB helpers, DML bandwidth context, and timing/plane state structures populated elsewhere in Display Core.

## Integration Points

This file is a central integration layer between DC state transitions and ASIC-specific hardware block implementations. Display update code can build reusable `block_sequence` arrays through the `hwss_add_*()` API and execute them through `hwss_execute_sequence()`. Generation-specific code supplies the underlying callback implementations through `dc->hwss`, `dc->hwseq->funcs`, and block function tables.

It integrates with DMUB through `dc_wake_and_execute_dmub_cmd()`, `dc_dmub_srv_subvp_save_surf_addr()`, fast DMUB hardware locks, and SubVP/FAMS2 conditions. It integrates with DML-derived state through DET, MCACHE, DLG/TTU/RQ, global sync, and p-state decision inputs. It also bridges display writeback, compression, output formatting, cursor, blanking, self-refresh, and power-gating flows into the same sequencing model.

## Risks

- `hwss_build_fast_sequence()` increments `*num_steps` directly and does not check `MAX_HWSS_BLOCK_SEQUENCE_SIZE`, unlike the `hwss_add_*()` helpers. A future increase in emitted fast-sequence operations could overrun the caller-provided array unless all callers size and constrain inputs carefully.
- Some wrappers assume non-null nested objects or function tables while others guard them. For example, paths that dereference `tg->funcs`, `opp->funcs`, `hubbub->funcs`, or `pipe_ctx->plane_state` rely on callers supplying fully initialized state.
- Sequence ordering is hardware-sensitive. Moving locks, DMUB commands, DCC metadata waits, output CSC programming, or manual triggers can cause visible corruption, missed flips, or stale double-buffered state.
- The file stores pointers inside deferred sequence parameter unions. Callers must ensure referenced pipes, planes, streams, matrices, and config structures remain valid until execution.
- Polling loops use fixed microsecond/millisecond bounds. Too-short timeouts can assert on slow hardware; too-long waits can harm modeset/update latency.
- Visual-confirm helpers touch topology-specific fields and can misrepresent state if called on incomplete or unexpected pipe graphs.

## Test and Build Signals

Useful build coverage is a DRM/AMDGPU kernel build with this Display Core path enabled, because most errors here are type, enum, callback-signature, or missing-prototype regressions. Runtime signals include successful modesets, plane flips, cursor updates, HDR/output CSC changes, DSC enable/disable, ODM transitions, SubVP/FAMS2 cases, writeback operations, and suspend/resume or power-gating transitions on supported AMD display hardware.

Debug validation can use visual-confirm modes, blank/flip pending assertions, MPCC disconnect pending waits, DSC state readback, and DMUB command completion behavior. There are no local unit tests in this file; confidence comes from kernel build coverage plus hardware/display validation across representative ASIC generations and topologies.

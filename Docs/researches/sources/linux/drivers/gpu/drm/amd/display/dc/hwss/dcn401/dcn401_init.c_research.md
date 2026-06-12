# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn401/dcn401_init.c

## Purpose
This file binds DCN 4.01 hardware sequencer implementations into the Display Core callback tables. It does not perform hardware programming itself; it selects which generation-specific or inherited helper handles each public HWSS operation and each private sequencer operation.

## Important APIs/Data Structures
The only exported function is `dcn401_hw_sequencer_init_functions(struct dc *dc)`, which assigns `dc->hwss = dcn401_funcs` and `dc->hwseq->funcs = dcn401_private_funcs`. The important data structures are the static `struct hw_sequencer_funcs dcn401_funcs` and `struct hwseq_private_funcs dcn401_private_funcs`.

`dcn401_funcs` maps public operations to a mixture of DCN401 implementations and inherited DCE/DCN helpers. DCN401-specific entries include `program_gamut_remap`, `init_hw`, `program_front_end_for_ctx`, `post_unlock_program_front_end`, `trigger_3dlut_dma_load`, `enable_stream`, `unblank_stream`, `disable_plane_sequence`, `interdependent_update_lock`, `prepare_bandwidth`, `optimize_bandwidth`, `update_bandwidth`, `set_cursor_position`, `update_cursor_offload_pipe`, `apply_idle_power_optimizations`, `hardware_release`, `disable_link_output`, `wait_for_dcc_meta_propagation`, `dmub_hw_control_lock`, `fams2_update_config`, `dmub_hw_control_lock_fast`, `program_outstanding_updates`, `detect_pipe_changes`, `enable_plane_sequence`, `update_dchubp_dpp_sequence`, `post_unlock_reset_opp_sequence`, and `wait_for_mpcc_disconnect_sequence`.

`dcn401_private_funcs` supplies private hooks such as `reset_hw_ctx_wrap`, `enable_stream_timing`, `plane_atomic_power_down`, `plane_atomic_power_down_sequence`, `update_odm`, `update_odm_sequence`, `set_mcm_luts`, `perform_3dlut_wa_unlock`, `program_pipe_sequence`, `dc_ip_request_cntl`, and sequence variants for disconnect, blanking, writeback, MALL, HDR multiplier, p-state verification, and reset back end.

## Control Flow
At ASIC/resource initialization time, higher-level DC code calls `dcn401_hw_sequencer_init_functions`. The function performs two structure assignments and returns. Later display operations dispatch through the populated function pointers, so the effective control flow of the display pipeline depends on this table: inherited routines handle stable older behavior while DCN401 routines override areas where DCN 4.01 sequencing differs.

## Dependencies
The file includes DCE110 and DCN10/20/21/30/31/32/35 HW sequence headers plus `dcn401/dcn401_hwseq.h` and its own init header. Those includes provide the symbols installed into the tables. It depends on `struct dc` having `hwss` and `hwseq->funcs` members compatible with these tables.

## Integration Points
This is the integration shim between the DCN401 resource/ASIC bring-up path and the rest of Display Core. Public `dc->hwss` callbacks are used by commit, link, cursor, bandwidth, and pipe-management paths. Private `dc->hwseq->funcs` callbacks are used inside HWSS and generation-specific helper code. The table also integrates sequence-builder support by wiring DCN401 `_sequence` functions where available.

## Risks
The main risk is incorrect function-table selection. A wrong inherited helper can miss DCN401-specific ordering, register semantics, or sequence support. Setting a callback to `NULL`, such as `apply_ctx_for_surface`, `does_plane_fit_in_mall`, `calculate_dccg_k1_k2_values`, or `populate_mcm_luts`, is intentional here but requires callers to guard optional hooks. The direct and sequence callback sets must stay consistent; otherwise normal commits and sequence-driven commits can diverge.

## Test/Build Signals
Compilation verifies that every assigned function symbol and table field exists. Runtime signals are broad: a DCN401 system should initialize hardware, light streams, update planes, perform bandwidth transitions, program color, disable planes, and release hardware through these callbacks. Missing table entries usually surface as skipped functionality, null callback guards, or crashes in unguarded callers.

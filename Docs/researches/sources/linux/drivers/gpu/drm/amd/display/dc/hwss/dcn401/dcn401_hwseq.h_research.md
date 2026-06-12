# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn401/dcn401_hwseq.h

## Purpose
This header declares the DCN 4.01 hardware sequencer entry points implemented in `dcn401_hwseq.c`. It is the contract consumed by the DCN 4.01 init table and also by later hardware generations that reuse DCN 4.01 sequencing pieces.

## Important APIs/Data Structures
The header exposes initialization, stream, color, bandwidth, power, pipe, writeback, and block-sequence APIs. Major declarations include `dcn401_init_hw`, `dcn401_program_gamut_remap`, `dcn401_set_mcm_luts`, `dcn401_set_output_transfer_func`, `dcn401_enable_stream_timing`, `dcn401_enable_stream`, `dcn401_disable_link_output`, `dcn401_set_cursor_position`, `dcn401_apply_idle_power_optimizations`, `dcn401_prepare_bandwidth`, `dcn401_optimize_bandwidth`, `dcn401_update_bandwidth`, `dcn401_program_front_end_for_ctx`, `dcn401_post_unlock_program_front_end`, `dcn401_detect_pipe_changes`, and `dcn401_reset_hw_ctx_wrap`.

It also declares many sequence-specific functions such as `dcn401_program_pipe_sequence`, `dcn401_plane_atomic_power_down_sequence`, `dcn401_plane_atomic_disconnect_sequence`, `dcn401_blank_pixel_data_sequence`, writeback sequence helpers, `dcn401_enable_plane_sequence`, `dcn401_update_dchubp_dpp_sequence`, `dcn401_update_mpcc_sequence`, `dcn401_wait_for_mpcc_disconnect_sequence`, `dcn401_program_mall_pipe_config_sequence`, and `dcn401_hw_wa_force_recovery_sequence`. The local data structures are `enum ips_ono_state` and `struct ips_ono_region_state`, which describe desired/current ONO power states, though this header mainly serves function declaration use.

## Control Flow
This file has no executable control flow. Its declarations define how `dcn401_init.c` can populate `struct hw_sequencer_funcs` and `struct hwseq_private_funcs`, and how related HWSS code can call sequence-builder helpers. Include guards prevent duplicate declaration, and includes pull in DC core, stream, private sequencer, public sequencer, and DCN401 DCCG types needed by the prototypes.

## Dependencies
The header depends on `inc/core_types.h`, `dc.h`, `dc_stream.h`, `hw_sequencer_private.h`, `hwss/hw_sequencer.h`, and `dcn401/dcn401_dccg.h`. Most prototypes use forward-declared or included DC types: `struct dc`, `struct dc_state`, `struct pipe_ctx`, `struct dc_plane_state`, `struct dc_stream_state`, `struct dc_link`, `struct link_resource`, `struct dc_link_settings`, `struct dpp`, `struct hubp`, `struct resource_pool`, `struct block_sequence_state`, and `union block_sequence_params`.

## Integration Points
The primary integration point is `dcn401_init.c`, which maps these symbols into the generation-specific hardware sequencer function tables. `dcn42_init.c` also reuses several declarations from this header for DCN 4.2 behavior, including gamut remap, stream enable, DCN401 front-end programming, cursor positioning, link disable, FAMS2 config, and bandwidth update. Sequence-builder declarations are used by the HWSS sequence execution infrastructure and by private function table hooks.

## Risks
Because this is a generation contract header, signature drift between declarations, implementations, and function-table slots will break compilation or, worse, cause the wrong callback shape to be assigned if related table types change. The header exports both direct and sequence-based variants, so future edits must keep behavior parity between direct programming paths and delayed sequence paths. The include list is relatively broad; changes to included core structures can expand rebuild scope.

## Test/Build Signals
The main signal is successful compilation of `dcn401_hwseq.c`, `dcn401_init.c`, and any later-generation files including this header. Link-time errors would identify missing implementation symbols. Runtime coverage is indirect through every hardware sequencer callback installed from the declared functions.

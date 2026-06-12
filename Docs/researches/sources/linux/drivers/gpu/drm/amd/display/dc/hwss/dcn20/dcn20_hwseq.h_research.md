# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn20/dcn20_hwseq.h

## Purpose
This header declares the DCN20 hardware sequencer operations used by DCN20 constructor tables and by DCN10/DCN20 shared sequencing code. It captures the DCN2 extension points for color, front-end programming, pipe updates, ODM, writeback, DMData, VM, power gating, stream timing, bandwidth, GSL, and display pattern generation.

## Important APIs/Data Structures
The declared APIs include `dcn20_program_front_end_for_ctx()`, `dcn20_post_unlock_program_front_end()`, `dcn20_update_plane_addr()`, `dcn20_update_mpcc()`, `dcn20_update_dchubp_dpp()`, `dcn20_enable_plane()`, `dcn20_disable_plane()`, `dcn20_enable_stream_timing()`, `dcn20_enable_stream()`, `dcn20_unblank_stream()`, `dcn20_prepare_bandwidth()`, `dcn20_optimize_bandwidth()`, `dcn20_update_bandwidth()`, `dcn20_reset_hw_ctx_wrap()`, `dcn20_reset_back_end_for_pipe()`, transfer/LUT/CSC helpers, blank/pixel data helpers, pipe lock helpers, power-gating helpers for DPP/HUBP/DSC, writeback helpers, DMData helpers, VM context initializers, GSL helpers, ODM helpers, and pipe change detection.

Important parameter structures include `struct dc`, `struct dc_state`, `struct pipe_ctx`, `struct dc_plane_state`, `struct dc_stream_state`, `struct dce_hwseq`, `struct timing_generator`, `struct output_pixel_processor`, `struct dc_writeback_info`, `struct dc_virtual_addr_space_config`, and `struct dc_phy_addr_space_config`.

## Control Flow
The header has no implementation, but it exposes the functions used to build DCN20 sequencing tables and to override DCN10 behavior. The declarations divide into commit orchestration (`program_front_end_for_ctx`, post-unlock, pipe change detection), per-pipe programming (`enable_plane`, `update_dchubp_dpp`, `update_mpcc`, `update_odm`), stream/back-end control (`enable_stream_timing`, `enable_stream`, `unblank_stream`, reset), power/bandwidth control, and auxiliary feature programming such as writeback, DMData, VM, test patterns, and GSL locks.

## Dependencies
It includes `hw_sequencer_private.h`, which supplies the private Display Core sequencer and core display type declarations needed for prototypes. The concrete block and resource structures are supplied through that include path or by files that include this header after broader DC headers.

## Integration Points
DCN20 initialization code assigns these symbols into `dc->hwss` and `dc->hwseq->funcs`. `dcn10_init.c` also references `dcn20_program_front_end_for_ctx()` for DCN10. Other generation-specific files can reuse selected DCN20 helpers when their hardware blocks share sequencing requirements.

## Risks
This header is a cross-generation internal API surface. Changing signatures or semantics can break constructor tables, DCN10 reuse of DCN20 front-end orchestration, and generation-specific overrides. Several declarations are optional depending on hardware support, so callers must continue to guard function pointers and block callbacks.

## Test/Build Signals
Build signals include successful type checking for constructor assignments and all callers of these prototypes. Runtime signals are indirect: front-end commits, ODM transitions, writeback, DMData, VM setup, GSL lock handling, bandwidth updates, and stream enable/unblank paths should dispatch to the intended DCN20 implementations without NULL callback misuse.

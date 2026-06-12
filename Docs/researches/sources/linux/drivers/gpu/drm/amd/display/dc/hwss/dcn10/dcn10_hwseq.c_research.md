# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn10/dcn10_hwseq.c

## Purpose
This file implements the DCN1.0 hardware sequencer operations used by AMD Display Core to bring display hardware up, program streams and planes, apply color and cursor state, handle pipe locking, manage bandwidth/watermarks, and tear down or power-gate front-end/back-end resources. It is the baseline DCN sequencer that later DCN generations reuse or override.

## Important APIs/Data Structures
Key exported entry points include `dcn10_init_hw()`, `dcn10_init_pipes()`, `dcn10_power_down_on_boot()`, `dcn10_enable_stream_timing()`, `dcn10_program_pipe()`, `dcn10_post_unlock_program_front_end()`, `dcn10_prepare_bandwidth()`, `dcn10_optimize_bandwidth()`, `dcn10_reset_hw_ctx_wrap()`, `dcn10_disable_plane()`, `dcn10_plane_atomic_disconnect()`, `dcn10_plane_atomic_disable()`, `dcn10_update_plane_addr()`, `dcn10_update_mpcc()`, `dcn10_set_input_transfer_func()`, `dcn10_set_output_transfer_func()`, `dcn10_program_output_csc()`, cursor functions, vupdate interrupt helpers, timing synchronization helpers, and debug-state loggers.

The core data structures are `struct dc`, `struct dc_state`, `struct pipe_ctx`, `struct dc_stream_state`, `struct dc_plane_state`, `struct dce_hwseq`, `struct resource_pool`, `struct hubp`, `struct dpp`, `struct mpc`, `struct output_pixel_processor`, `struct timing_generator`, and bandwidth objects under `context->bw_ctx.bw.dcn`.

## Control Flow
Initialization starts in `dcn10_init_hw()`: clocks and DCCG are initialized, VGA is disabled if needed, BIOS golden init runs unless DMUB optimized init already handled it, firmware clock references are copied, link encoders are initialized, active links are detected, DP displays are blanked, plane power gating is enabled, pipes are initialized, audio/panel/ABM/DMCU are initialized, DIO memory power is adjusted, clock gating is enabled, and watermark ranges are reported. `dcn10_init_pipes()` blanks active controllers, resets DET size and MPC state, resets HUBP/DPP resources, disconnects MPCCs, disables planes, initializes timing generators, and selectively preserves seamless boot pipes.

Stream timing enable programs the pixel clock, tracks TMDS symbol-clock state, programs OTG timing/global blank color, blanks if needed, then enables the CRTC. Pipe programming updates global sync and VTG parameters on the top pipe, blanks or unblanks pixel data, powers up the plane on full update, programs HUBP/DPP/scaler/MPCC/cursor/color/surface config/address, applies HDR multiplier, and programs input/output transfer functions. Plane disable first disconnects MPCC, waits for idle, disables clocks, power-gates DPP/HUBP, clears pipe resource pointers, and may apply the DCN1 stutter workaround when all pipes are gated.

Bandwidth control is split into `prepare_bandwidth()` and `optimize_bandwidth()`: both update clocks and program hubbub watermarks, with prepare using pre-update clock behavior and optimize using post-update behavior. Locking uses OTG master update locks for normal pipe updates, MPC cursor locks or DMUB inbox locks for cursor updates, and per-pipe wait logic to avoid programming during busy VUPDATE windows. Timing sync helpers align vblank DTOs, trigger OTG resets, and program per-frame CRTC position reset.

## Dependencies
The file depends on DC core types and resource helpers, Linux delay helpers, DCE/DIO/link services, DMCU/ABM, DCCG/clock manager, HUBP/HUBBUB, DPP, MPC, OPP, timing generator, DSC, DMUB PSR/hardware lock/outbox services, color-management helpers, custom fixed/custom-float conversion, register helper macros, DPCD definitions, and `dc_state_priv.h` SubVP classification helpers.

## Integration Points
This implementation is wired into `dc->hwss` and `dc->hwseq->funcs` by the DCN10 constructor in `dcn10_init.c`. It calls down into hardware block vtables for actual register programming, and it is called by higher Display Core commit paths for init, stream timing, pipe programming, plane updates, page flips, cursor updates, bandwidth sequencing, stream blanking, and power management. DCN20 imports several DCN10 helpers and inherits this baseline behavior where newer hardware does not override it.

## Risks
The file is sequencing-sensitive: many operations must happen under the right update lock, around VUPDATE/VBLANK, or after MPCC disconnect pending bits clear. The code assumes common mappings such as HUBP/DPP/MPCC instance alignment in several paths. Power-gating paths rely on `DC_IP_REQUEST_CNTL` and domain register availability, and incorrect gating can strand resources or cause underflow. Cursor position transforms are complex for rotation, mirroring, pipe split, ODM, and viewport clipping. Bandwidth and DPPCLK updates must avoid lowering clocks before hardware has latched new timing. Multiple hardware workarounds (`DEGVIDCN10_253`, `DEGVIDCN10_254`, false OPTC underflow, stereo/stutter, recovery) are easy to regress because they encode ASIC-specific ordering assumptions.

## Test/Build Signals
Build signals include successful resolution of all block vtables, register fields, color helpers, DMUB helpers, and DML bandwidth structures. Runtime signals include clean boot/resume init, no VGA/DIG leftovers after handoff, stable mode set, no pstate verification failures, no HUBP/OPTC underflows, correct MPCC disconnect completion, successful cursor updates across rotation/split cases, correct page-flip status, correct vupdate interrupt placement, and expected watermark/clock changes during bandwidth prepare/optimize.

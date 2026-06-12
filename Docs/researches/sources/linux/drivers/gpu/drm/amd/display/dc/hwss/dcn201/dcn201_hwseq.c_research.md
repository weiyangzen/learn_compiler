# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn201/dcn201_hwseq.c

## Purpose
This file implements DCN 2.0.1-specific hardware sequencing, mainly address translation for UMA, DCN201 hardware initialization, MPCC plane connect/disconnect behavior, cursor and dmdata address programming, pipe locking, and stream unblanking.

## Important APIs/Data Structures
Exported APIs include `dcn201_update_plane_addr`, `dcn201_init_blank`, `dcn201_init_hw`, `dcn201_plane_atomic_disconnect`, `dcn201_update_mpcc`, `dcn201_pipe_control_lock`, `dcn201_set_cursor_attribute`, `dcn201_set_dmdata_attributes`, and `dcn201_unblank_stream`. Important structures include `dc`, `dce_hwseq`, `resource_pool`, `dc_state`, `pipe_ctx`, `dc_plane_state`, `hubp`, `dpp`, `mpc`, `output_pixel_processor`, `timing_generator`, and `dc_plane_address`.

## Control Flow
Plane address updates copy the plane address, patch stereo split addressing when needed, translate GPU framebuffer addresses into UMA-relative addresses, program HUBP flip/address state, and restore patched state. `dcn201_init_hw` initializes clocks, DCCG, BIOS golden state, link encoders, MMHUB VM setup, blanking, timing-generator locks, DPP reset, MPC reset, OPP state, HUBP/DPP pipe context, DWB MCIF pointers, audio, DIO memory, and clock gating. MPCC updates build blend configuration, remove stale MPCCs, optionally update only blending, then insert the DPP into the MPC tree. Stream unblanking builds encoder params and handles DP/eDP-specific unblank/backlight paths.

## Dependencies
The file uses resource, hubp, dchubbub, timing generator, OPP, IPP, MPC, DCCG, clock manager, DCE HWSEQ, DCN10 hubbub, DCN10 DIO, and register-helper interfaces. Register access goes through `REG_READ`, `REG_UPDATE`, and related macros.

## Integration Points
`dcn201_init.c` wires these functions into `dc->hwss` and `dc->hwseq->funcs`. The functions are called by generic DC apply, flip, boot, blanking, cursor, dmdata, and pipe-lock paths.

## Risks
Address conversion mutates copied and sometimes live plane/cursor/dmdata addresses, so incorrect FB base/top/offset state can program invalid UMA addresses. MPCC removal and insertion depend on accurate OPP tree state. Init sequencing touches many hardware blocks and can regress boot, hibernate resume, or pstate safety if order changes. Several invalid-instance paths hit `BREAK_TO_DEBUGGER`.

## Test/Build Signals
Build should verify prototypes and function pointer signatures. Runtime signals include DCN201 boot, resume, stereo display flips, cursor updates, dmdata metadata delivery, MPCC blend changes, plane disconnect, eDP unblank/backlight, and clock-gating behavior.

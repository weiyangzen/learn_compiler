# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn30/dcn30_hwseq.h

## Purpose
This header declares the DCN 3.0 HWSS implementation surface for init, color, writeback, metadata, MALL, bandwidth, pattern generation, pending updates, and debug data.

## Important APIs/Data Structures
It declares DCN30 functions such as `dcn30_init_hw`, writeback operations, `dcn30_mmhubbub_warmup`, color/LUT functions, gamut remap, infoframe and dmdata functions, MALL helpers, hardware release, pattern generator, HUBP blank, bandwidth preparation, pending update wait, and underflow debug capture. It forward declares `struct dc` and `struct dc_underflow_debug_data` and includes `hw_sequencer_private.h`.

## Control Flow
No executable code lives here. The prototypes are consumed by `dcn30_init.c` and later generation init files that install or reuse DCN30 hooks.

## Dependencies
The declarations rely on shared DC display types: `pipe_ctx`, `dc_plane_state`, `dc_stream_state`, `dc_writeback_info`, `dc_state`, `dc_cursor_attributes`, timing/color enums, and transfer-function structures.

## Integration Points
This header is the compile-time contract between `dcn30_hwseq.c` and generation constructors. It also provides reusable declarations for DCN301/DCN302/DCN303/DCN31/DCN314 code.

## Risks
Function signature drift would break many table assignments. Because this header exposes broad HWSS behavior, changing one prototype can affect several ASIC generations.

## Test/Build Signals
Compiler errors at init-table assignments and call sites are the main signal. Runtime validation follows from every public HWSS hook declared here.

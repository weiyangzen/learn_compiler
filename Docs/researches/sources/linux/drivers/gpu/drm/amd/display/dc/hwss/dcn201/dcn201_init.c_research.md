# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn201/dcn201_init.c

## Purpose
This file constructs the DCN 2.0.1 hardware sequencer tables. It inherits many DCN10/DCN20/DCE110 routines but replaces specific hooks with DCN201 implementations.

## Important APIs/Data Structures
The public constructor is `dcn201_hw_sequencer_construct(struct dc *dc)`. The public `dcn201_funcs` table installs DCN201-specific `init_hw`, `update_plane_addr`, `unblank_stream`, `pipe_control_lock`, `set_cursor_attribute`, and `set_dmdata_attributes`. The private `dcn201_private_funcs` table installs DCN201 plane disconnect, MPCC update, and init blank routines.

## Control Flow
The constructor copies the two static tables into `dc->hwss` and `dc->hwseq->funcs`. Later generic display code calls these function pointers. Some entries are intentionally `NULL`, such as `power_down_on_boot`, stream gating hooks, DSC power gating, and init pipes.

## Dependencies
It includes DCE110, DCN10, DCN20, and DCN201 HWSEQ headers plus `dcn201_init.h`. This shows the generation is a delta over earlier implementations rather than a standalone implementation.

## Integration Points
The constructor is selected by DCN201 resource creation. It exposes DCN201 UMA address handling and custom init/MPCC behavior through the generic DC HWSS interface.

## Risks
The table mixes generations, so correctness depends on compatibility between inherited DCN20 behavior and DCN201-specific hardware. Intentional `NULL` hooks must be tolerated by callers. Any missing override could route DCN201 hardware through a nonmatching DCN20 path.

## Test/Build Signals
Build signals include function-pointer type checking. Runtime signals include DCN201 boot/init, plane flips using UMA address translation, MPCC updates, cursor programming, dmdata metadata, and eDP/DP unblank paths.

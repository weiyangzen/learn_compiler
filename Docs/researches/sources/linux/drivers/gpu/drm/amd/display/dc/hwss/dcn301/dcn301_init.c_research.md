# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn301/dcn301_init.c

## Purpose
This file constructs DCN 3.0.1 hardware sequencer tables using mostly DCN30, DCN21, DCN20, DCN10, and DCE110 functions. It provides DCN301 table selection without DCN301-specific behavior in `dcn301_hwseq.c`.

## Important APIs/Data Structures
The constructor is `dcn301_hw_sequencer_construct(struct dc *dc)`. The public table uses DCN30 color/log/writeback/metadata functions, DCN21 power/backlight functions, and DCN20 pipe/plane functions. The private table uses DCN30 transfer/blend/writeback-tree functions with DCN20 private sequencing.

## Control Flow
The constructor copies `dcn301_funcs` into `dc->hwss` and `dcn301_private_funcs` into `dc->hwseq->funcs`. All behavior is executed later through indirect HWSS calls.

## Dependencies
It includes DCE110, DCN10, DCN20, DCN21, DCN30, and DCN301 HWSEQ headers plus `dcn301_init.h`.

## Integration Points
The constructor is selected for DCN301 ASIC setup. It integrates with generic DC code through the same public/private function-table model as other generations.

## Risks
The table points `init_hw` to `dcn10_init_hw` while using several DCN30 feature hooks; that inheritance mix must match DCN301 hardware expectations. The header guard comment in the paired header references DCN30, which is cosmetic but confusing.

## Test/Build Signals
Build checks table entries. Runtime signals include DCN301 boot, writeback, color, dmdata, power optimization, and pending-update behavior through inherited implementations.

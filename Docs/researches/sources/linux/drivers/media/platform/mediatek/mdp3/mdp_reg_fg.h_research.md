# Research: sources/linux/drivers/media/platform/mediatek/mdp3/mdp_reg_fg.h

## Purpose
Defines register offsets and masks for the MDP3 FG block.

## Important APIs/Data Structures
Provides trigger, control, clock-enable, and tile-info registers: `MDP_FG_TRIGGER`, `MDP_FG_FG_CTRL_0`, `MDP_FG_FG_CK_EN`, `MDP_FG_TILE_INFO_0`, and `MDP_FG_TILE_INFO_1`.

## Control Flow
No executable flow exists. FG ops pulse trigger reset/init, configure frame-level enable bits, and write tile metadata per sub-frame.

## Dependencies
No includes; pure constants.

## Integration Points
Included by `mtk-mdp3-comp.c`, mainly for MT8195/MT8188 pipelines.

## Risks
Tile-info registers accept firmware-generated packed values; layout mismatch causes sub-frame artifacts.

## Test/Build Signals
Runtime coverage requires pipelines containing FG components and SCP-generated tile parameters.

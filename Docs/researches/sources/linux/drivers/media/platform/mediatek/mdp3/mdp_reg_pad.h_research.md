# Research: sources/linux/drivers/media/platform/mediatek/mdp3/mdp_reg_pad.h

## Purpose
Defines MDP3 padding block register offsets and masks.

## Important APIs/Data Structures
Provides control, picture size, width size, and height size constants with masks.

## Control Flow
No executable flow exists. PAD ops initialize control/reset size registers and write per-sub-frame picture size.

## Dependencies
No includes; pure register map.

## Integration Points
Included by `mtk-mdp3-comp.c` for MT8195 padding components.

## Risks
Padding size fields are firmware-generated packed values; register mismatch can alter image boundaries.

## Test/Build Signals
Pipelines with PAD components provide runtime coverage.

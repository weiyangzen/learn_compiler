# Research: sources/linux/drivers/media/platform/mediatek/mdp3/mdp_reg_merge.h

## Purpose
Defines MDP3 MERGE block register offsets and masks.

## Important APIs/Data Structures
Constants include enable and several configuration registers: `MDP_MERGE_ENABLE`, `MDP_MERGE_CFG_0`, `MDP_MERGE_CFG_4`, `MDP_MERGE_CFG_12`, `MDP_MERGE_CFG_24`, and `MDP_MERGE_CFG_25`.

## Control Flow
No executable flow exists. RSZ sub-frame ops write MERGE registers for MT8195/MT8188 merge-assisted resize paths.

## Dependencies
No includes; pure register map.

## Integration Points
Included by `mtk-mdp3-comp.c`, especially when RSZ2/RSZ3 configure corresponding MERGE2/MERGE3.

## Risks
All masks are full-width, so callers must provide exact safe values. Merge routing errors can break split/dual-pipe output.

## Test/Build Signals
Dual-pipe or RSZ2/RSZ3 pipelines validate these constants at runtime.

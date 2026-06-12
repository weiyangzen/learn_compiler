# Research: sources/linux/drivers/media/platform/mediatek/mdp3/mdp_reg_tdshp.h

## Purpose
Defines MDP3 TDSHP and histogram register offsets and masks.

## Important APIs/Data Structures
Constants cover histogram config, TDSHP control/configuration, input/output size and offset, luma histogram initialization, two-dimensional result init, and contour histogram init.

## Control Flow
No executable flow exists. TDSHP ops enable the block, reset histogram memories, configure frame-level flags, and program sub-frame size/histogram registers.

## Dependencies
No includes; pure constants.

## Integration Points
Included by `mtk-mdp3-comp.c` TDSHP operations.

## Risks
Histogram reset loops use platform `tdshp_hist_num`; wrong register spacing or masks can leave stale histogram state. TDSHP effects are image-quality sensitive.

## Test/Build Signals
Pipelines with TDSHP enabled and repeated frames validate histogram reset and output stability.

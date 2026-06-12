# Research: sources/linux/drivers/media/platform/mediatek/mdp3/mdp_reg_hdr.h

## Purpose
Defines MDP3 HDR register offsets and masks.

## Important APIs/Data Structures
Includes top/relay control, size registers, histogram controls, histogram address, and tile position constants with masks.

## Control Flow
No executable flow exists. HDR ops enable the block, configure relay/top bits, program sub-frame sizes and histogram settings.

## Dependencies
No includes; pure register constants.

## Integration Points
Included by `mtk-mdp3-comp.c` HDR operations.

## Risks
Histogram enable/address bits and multi-size fields must align with firmware config. Wrong masks can corrupt HDR/DRE behavior.

## Test/Build Signals
Build references plus MT8195 HDR pipeline tests with histogram-enabled frames validate the map.

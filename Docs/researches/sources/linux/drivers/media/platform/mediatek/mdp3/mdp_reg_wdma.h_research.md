# Research: sources/linux/drivers/media/platform/mediatek/mdp3/mdp_reg_wdma.h

## Purpose
Defines MDP3 WDMA destination DMA register offsets and masks.

## Important APIs/Data Structures
Offsets cover enable/reset/configuration, source and clip sizes, clip coordinates, destination pitch, alpha, buffer control, UV pitch, per-plane destination offsets, debug flow control, and destination base addresses.

## Control Flow
No executable flow exists. WDMA ops reset/poll, program destination base addresses and pitches, set alpha, configure sub-frame offsets/sizes, wait EOF, and disable the block.

## Dependencies
No includes; pure register constants.

## Integration Points
Included by `mtk-mdp3-comp.c`, primarily for MT8183 WDMA output paths.

## Risks
Destination DMA address and offset masks are memory-safety critical. Incorrect clip/stride setup can corrupt buffers or produce short writes.

## Test/Build Signals
WDMA output pipelines, multi-plane formats, clipping, and EOF wait behavior validate these definitions.

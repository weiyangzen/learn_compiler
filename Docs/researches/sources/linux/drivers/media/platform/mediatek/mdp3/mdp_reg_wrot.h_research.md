# Research: sources/linux/drivers/media/platform/mediatek/mdp3/mdp_reg_wrot.h

## Purpose
Defines MDP3 WROT register offsets and masks for write-rotator destination DMA, rotation, stride, dither, matrix, 10-bit, and pre-ultra control.

## Important APIs/Data Structures
Important constants include `VIDO_CTRL`, `VIDO_SOFT_RST`, `VIDO_CROP_OFST`, `VIDO_TAR_SIZE`, offset/stride registers for Y/C/V, `VIDO_CTRL_2`, `VIDO_DITHER`, `VIDO_DMA_PREULTRA`, `VIDO_IN_SIZE`, `VIDO_ROT_EN`, `VIDO_MAT_CTRL`, `VIDO_SCAN_10BIT`, `VIDO_PENDING_ZERO`, and base address registers.

## Control Flow
No executable flow exists. WROT ops reset/poll, program base addresses, format/control bits, strides, matrix, dither alpha, FIFO/filter workarounds, sub-frame offsets/sizes, enable rotation, wait EOF, and disable the block.

## Dependencies
No includes; pure register constants.

## Integration Points
Included by `mtk-mdp3-comp.c`; used by WROT output components on MT8183/MT8195-style platforms.

## Risks
WROT controls memory writes and rotation. Address, stride, 10-bit, and rotation-enable masks are critical for buffer safety and image orientation.

## Test/Build Signals
Rotation, multi-plane output, 10-bit output, filter-constraint paths, and DMA timeout tests validate this map.

# Research: sources/linux/drivers/media/platform/mediatek/jpeg/mtk_jpeg_dec_reg.h

## Purpose
Defines JPEG decoder register offsets, interrupt bits, and hardware block constants used by the MediaTek decoder.

## Important APIs/Data Structures
Important constants include `MTK_JPEG_BLOCK_MAX`, `MTK_JPEG_DCTSIZE`, `BIT_INQST_MASK_*`, and `JPGDEC_REG_*` offsets for reset, bitstream, component, stride, destination, trigger, interrupt, and 34-bit extension registers.

## Control Flow
No executable flow exists. The constants drive `readl`/`writel` sequences in `mtk_jpeg_dec_hw.c`.

## Dependencies
The header is standalone but assumes Linux-style integer and bit usage in including files.

## Integration Points
Included by `mtk_jpeg_dec_hw.h`; therefore it reaches parser and decoder users indirectly.

## Risks
Incorrect offsets or masks directly corrupt hardware programming. Extension-register offsets must match the variant's 34-bit DMA capability.

## Test/Build Signals
Compile-time signal is inclusion by decoder hardware code. Runtime signals are correct IRQ status clearing, valid decoded output, and no DMA faults when high addresses are used.

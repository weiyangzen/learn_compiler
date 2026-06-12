# Research: sources/linux/drivers/media/platform/mediatek/jpeg/mtk_jpeg_dec_hw.h

## Purpose
Declares the JPEG decoder hardware contract shared by the parser, core scheduler, and decoder hardware implementation.

## Important APIs/Data Structures
Defines `MTK_JPEG_COMP_MAX`, decode result constants, `struct mtk_jpeg_dec_param`, `struct mtk_jpeg_bs`, and `struct mtk_jpeg_fb`. The parameter struct carries dimensions, sampling factors, component IDs, quantization table IDs, MCU counts, DMA grouping, strides, component sizes, and chosen V4L2 destination format.

## Control Flow
No executable flow lives here. The intended flow is: parser fills basic SOF fields, `mtk_jpeg_dec_fill_param` derives hardware fields, `mtk_jpeg_dec_set_config` programs registers from `mtk_jpeg_bs` and `mtk_jpeg_fb`, and `mtk_jpeg_dec_start` begins decoding.

## Dependencies
Includes videobuf2 core types and `mtk_jpeg_dec_reg.h` for block/DCT constants used in derived fields.

## Integration Points
This is the narrow header used by `mtk_jpeg_dec_parse.c` and the JPEG core to avoid depending on private helper functions inside `mtk_jpeg_dec_hw.c`.

## Risks
The struct is a cross-file ABI inside the driver; field layout changes require corresponding parser, core, and hardware-programming changes. Component arrays assume at most three JPEG components.

## Test/Build Signals
Compile failures around missing fields in parser or core code quickly expose incompatible changes. Runtime validation should include grayscale and 3-component JPEGs with 420/422/444 sampling.

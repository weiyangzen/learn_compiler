# Research: sources/linux/drivers/media/platform/mediatek/jpeg/Makefile

## Purpose
This Makefile composes the MediaTek JPEG codec driver and its per-core hardware support objects.

## Important APIs/Data Structures
- `obj-$(CONFIG_VIDEO_MEDIATEK_JPEG) += mtk_jpeg.o mtk-jpeg-enc-hw.o mtk-jpeg-dec-hw.o`.
- `mtk_jpeg-y := mtk_jpeg_core.o mtk_jpeg_dec_parse.o`.
- `mtk-jpeg-enc-hw-y := mtk_jpeg_enc_hw.o`.
- `mtk-jpeg-dec-hw-y := mtk_jpeg_dec_hw.o`.

## Control Flow
There is no runtime control flow. It defines build-time object composition for the JPEG codec.

## Dependencies
- Driven by `CONFIG_VIDEO_MEDIATEK_JPEG`.
- The core object depends on the JPEG decode parser object, while encoder and decoder hardware support are separate Kbuild units.

## Integration Points
- Links `mtk_jpeg_core.c` with parser code used during decode buffer queueing.
- Makes encoder and decoder hardware helpers available to platform devices matched by the core.

## Risks
- The module naming mixes underscore and hyphen forms, so references to module/object names must follow Kbuild exactly.
- The core includes headers for hardware helpers; if helper objects are not built with it, link failures would surface.

## Test/Build Signals
- Enabling `CONFIG_VIDEO_MEDIATEK_JPEG` should compile the core/parser and both hardware helper objects.
- Link coverage should catch missing symbols from `mtk_jpeg_enc_hw.o`, `mtk_jpeg_dec_hw.o`, or `mtk_jpeg_dec_parse.o`.

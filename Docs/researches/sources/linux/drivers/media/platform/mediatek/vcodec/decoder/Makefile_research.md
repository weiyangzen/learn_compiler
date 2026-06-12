# Research: sources/linux/drivers/media/platform/mediatek/vcodec/decoder/Makefile

## Purpose
The decoder `Makefile` builds the MediaTek decoder core module and the decoder hardware subdevice module.

## Important APIs/Data Structures
- `mtk-vcodec-dec.o` is composed from codec-specific decode interfaces, VPU interface code, message queue code, main decoder driver, common decoder V4L2 code, stateful/stateless policy files, and PM code.
- `mtk-vcodec-dec-hw.o` is composed from `mtk_vcodec_dec_hw.o`.
- Both object groups are gated by `CONFIG_VIDEO_MEDIATEK_VCODEC`.

## Control Flow
Kbuild links the main decoder module from H.264, VP8, VP9, AV1, and HEVC request/stateful implementations plus common plumbing. It also builds the hardware-component platform driver used by subdevice-based LAT/core architectures.

## Dependencies
It depends on decoder sources, common vcodec objects, V4L2 request/mem2mem infrastructure, and Kconfig backend selection from the common directory.

## Integration Points
The Makefile determines which codec implementation files are available to the public decoder driver data exported by `mtk_vcodec_dec_stateful.c` and `mtk_vcodec_dec_stateless.c`.

## Risks
Missing a codec-specific object can leave advertised capability bits without implementation. The hardware subdevice module must be built alongside the main decoder for platforms using parent/child device architecture.

## Test/Build Signals
Build output should include `mtk-vcodec-dec` and `mtk-vcodec-dec-hw` when the vcodec Kconfig symbol is enabled. Link success validates all referenced decoder pdata and media ops symbols.

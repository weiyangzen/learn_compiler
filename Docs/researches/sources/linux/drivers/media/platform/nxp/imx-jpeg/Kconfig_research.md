# Research: sources/linux/drivers/media/platform/nxp/imx-jpeg/Kconfig

## Purpose

This Kconfig file declares the i.MX8 JPEG encoder/decoder V4L2 mem2mem driver option.

## Important APIs/Data Structures

- `config VIDEO_IMX8_JPEG` is a tristate option for the integrated i.MX8 QXP/QM JPEG encoder/decoder.
- Dependencies require `V4L_MEM2MEM_DRIVERS`, `ARCH_MXC || COMPILE_TEST`, and `VIDEO_DEV`.
- It selects `VIDEOBUF2_DMA_CONTIG`, `V4L2_MEM2MEM_DEV`, and `V4L2_JPEG_HELPER`.

## Control Flow

There is no runtime flow. Kconfig determines whether the local Makefile builds the combined `mxc-jpeg-encdec` object. The selected helper symbols satisfy JPEG parsing, mem2mem scheduling, and DMA-contiguous buffer APIs used by the implementation.

## Dependencies

The option depends on the Linux media framework and i.MX platform build context, with `COMPILE_TEST` support for broader build coverage. It is included by the parent NXP media Kconfig.

## Integration Points

`sources/linux/drivers/media/platform/nxp/imx-jpeg/Makefile` consumes `CONFIG_VIDEO_IMX8_JPEG`. At runtime, `mxc-jpeg.c` binds device-tree compatibles for separate encoder and decoder instances.

## Risks

If `V4L2_JPEG_HELPER` is not selected, the parser calls in `mxc-jpeg.c` will fail to build. A single symbol covers both encoder and decoder mode support, so build-time selection does not distinguish the two runtime compatibles.

## Test/Build Signals

Build signals include enabling `CONFIG_VIDEO_IMX8_JPEG=m` and producing `mxc-jpeg-encdec.ko`. Runtime signals include either encoder or decoder compatible probing and registering `/dev/video*` with `mxc-jpeg-enc` or `mxc-jpeg-dec` naming.

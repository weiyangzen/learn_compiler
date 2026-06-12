# Research: sources/linux/drivers/media/platform/rockchip/rga/Kconfig

## Purpose
This Kconfig file defines the Rockchip Raster 2D Graphic Acceleration Unit V4L2 memory-to-memory driver option.

## Important APIs/Data Structures
It declares `config VIDEO_ROCKCHIP_RGA` as tristate with prompt `Rockchip Raster 2d Graphic Acceleration Unit`. Dependencies include `V4L_MEM2MEM_DRIVERS`, `VIDEO_DEV`, and `ARCH_ROCKCHIP || COMPILE_TEST`. It selects `VIDEOBUF2_DMA_SG` and `V4L2_MEM2MEM_DEV`.

## Control Flow
There is no runtime control flow. During configuration, enabling this symbol permits the RGA Makefile to build `rockchip-rga.o`, either built-in or as a module.

## Dependencies
The dependency set mirrors the implementation: V4L2 video device support, V4L2 mem2mem framework, scatter-gather vb2 DMA memory, and Rockchip architecture or compile-test builds.

## Integration Points
The top-level Rockchip Kconfig sources this file. The RGA Makefile consumes `CONFIG_VIDEO_ROCKCHIP_RGA`. The help text documents the hardware acceleration features exposed by `rga.c`, `rga-buf.c`, and `rga-hw.c`.

## Risks
Missing `select` entries can lead to unresolved symbols for vb2 SG or mem2mem helpers. Overly broad dependencies could expose the driver where DT/reset/clock assumptions are not valid.

## Test/Build Signals
Configuration should show the RGA option when dependencies are met. `CONFIG_VIDEO_ROCKCHIP_RGA=m` should build a `rockchip-rga` module; `=y` should link it built-in.

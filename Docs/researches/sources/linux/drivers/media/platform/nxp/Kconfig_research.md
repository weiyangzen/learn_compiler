# Research: sources/linux/drivers/media/platform/nxp/Kconfig

## Purpose

This Kconfig file groups NXP media platform driver options. It exposes camera receiver/sub-device drivers and memory-to-memory processing engines, and it includes nested Kconfig files for NXP subdirectories such as imx8-isi, dw100, and imx-jpeg.

## Important APIs/Data Structures

- `config VIDEO_IMX7_CSI` enables the NXP CSI bridge driver for i.MX6UL/L, i.MX7, and i.MX8M variants.
- `config VIDEO_IMX8MQ_MIPI_CSI2` enables the i.MX8MQ MIPI CSI-2 receiver.
- `config VIDEO_IMX_MIPI_CSIS` enables the CSIS receiver used on i.MX7/i.MX8 families.
- `config VIDEO_IMX_PXP` and `config VIDEO_MX2_EMMAPRP` enable V4L2 mem2mem processing engines.
- `source` statements include `imx8-isi/Kconfig`, `dw100/Kconfig`, and `imx-jpeg/Kconfig`.

## Control Flow

There is no runtime control flow. Kconfig resolution determines which source files the adjacent Makefile can compile. Dependency and `select` clauses pull in shared media framework support such as media controller, V4L2 fwnode parsing, subdev API support, videobuf2 DMA-contig, and V4L2 mem2mem support.

## Dependencies

Most options depend on `ARCH_MXC || COMPILE_TEST` and `VIDEO_DEV`. Capture/bridge drivers select `MEDIA_CONTROLLER`, `V4L2_FWNODE`, and `VIDEO_V4L2_SUBDEV_API`. Mem2mem drivers depend on `V4L_MEM2MEM_DRIVERS` and select `V4L2_MEM2MEM_DEV` plus relevant vb2 memory backends.

## Integration Points

The config symbols are consumed by `sources/linux/drivers/media/platform/nxp/Makefile` and nested Makefiles. They also gate whether platform drivers will match device-tree nodes at runtime. The nested `source` entries are integration points for driver families with their own options.

## Risks

Missing `select` entries can produce build failures in specific randconfig combinations. Overly broad dependencies can expose drivers on unsupported architectures, while overly narrow dependencies reduce `COMPILE_TEST` coverage. The source path strings must stay aligned with the kernel tree layout.

## Test/Build Signals

Useful build signals include `allyesconfig`, `allmodconfig`, and `COMPILE_TEST` builds where each symbol can be enabled. Runtime signals are indirect: if the symbol is enabled and the Makefile object builds, matching DT nodes should bind their platform drivers when dependencies such as clocks, PHYs, and media controller support are available.

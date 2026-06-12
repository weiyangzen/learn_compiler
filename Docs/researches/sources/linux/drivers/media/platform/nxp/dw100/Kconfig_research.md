# Research: sources/linux/drivers/media/platform/nxp/dw100/Kconfig

## Purpose

This Kconfig file declares the NXP i.MX DW100 hardware dewarper driver option. It exposes the driver as a V4L2 memory-to-memory engine that applies a programmable dewarping map to source images.

## Important APIs/Data Structures

- `config VIDEO_DW100` is the build symbol consumed by the local Makefile.
- The option is `tristate`, so the driver can be built in, built as `dw100.ko`, or disabled.
- Dependencies require V4L2 mem2mem drivers, `VIDEO_DEV`, and either `ARCH_MXC` or `COMPILE_TEST`.
- It selects `MEDIA_CONTROLLER`, `V4L2_MEM2MEM_DEV`, and `VIDEOBUF2_DMA_CONTIG`.

## Control Flow

There is no runtime control flow. Kconfig dependency resolution controls whether `dw100.c` is offered and then compiled. The selected framework symbols ensure the driver has the media-controller, mem2mem, and DMA-contiguous vb2 APIs it uses.

## Dependencies

The config depends on the parent NXP media menu and on Linux media framework symbols. It is intended for i.MX platforms but preserves cross-architecture build coverage through `COMPILE_TEST`.

## Integration Points

`sources/linux/drivers/media/platform/nxp/dw100/Makefile` consumes `CONFIG_VIDEO_DW100`. At runtime, the resulting driver binds DT nodes with compatible `nxp,imx8mp-dw100` from `dw100.c`.

## Risks

If `VIDEOBUF2_DMA_CONTIG` or `V4L2_MEM2MEM_DEV` are not selected, `dw100.c` will fail to compile. If the architecture dependency is widened without hardware guards, randconfig may expose missing platform-resource assumptions. The module name in help text must match the Makefile target.

## Test/Build Signals

Build signals include enabling `CONFIG_VIDEO_DW100=m` and observing `dw100.o` compiled into `dw100.ko`. Runtime signals include the platform driver probing an `nxp,imx8mp-dw100` node and registering a V4L2 mem2mem video device.

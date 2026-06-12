# Research: sources/linux/drivers/staging/media/ipu3/Kconfig

## Purpose

`ipu3/Kconfig` defines the configuration option for the Intel IPU3 ImgU staging driver. It controls whether the V4L2 image processing unit driver for Skylake and Kaby Lake SoCs is built in, built as a module, or omitted.

## Important APIs and Data Structures

The key configuration symbol is `VIDEO_IPU3_IMGU`, a tristate option named `Intel ipu3-imgu driver`. It depends on `PCI`, `VIDEO_DEV`, and `X86`, and selects `MEDIA_CONTROLLER`, `VIDEO_V4L2_SUBDEV_API`, `IOMMU_IOVA`, and `VIDEOBUF2_DMA_SG`.

## Control Flow

Kconfig has declarative control flow. When a user enables `VIDEO_IPU3_IMGU`, the selected dependencies ensure media controller support, V4L2 subdevice APIs, IOMMU IOVA management, and scatter-gather videobuf2 DMA support are included. The corresponding Makefile uses the same symbol to build `ipu3-imgu.o`.

## Dependencies

The driver is limited to X86 PCI systems with V4L2 video-device support. Its selected dependencies indicate that the implementation uses media graph entities, V4L2 subdevices, IOMMU address allocation, and VB2 DMA-SG memory handling.

## Integration Points

This Kconfig entry is consumed by `sources/linux/drivers/staging/media/ipu3/Makefile`. It is normally sourced by the parent staging media Kconfig. The help text identifies the runtime module name as `ipu3-imgu`.

## Risks

Because this is a staging driver, enabling it may expose APIs or behavior that are not yet stable. The dependency is X86-specific, so cross-architecture builds should not present this option. Missing parent Kconfig inclusion would make the Makefile symbol unreachable.

## Test and Build Signals

Build tests should verify `VIDEO_IPU3_IMGU=m` produces an `ipu3-imgu.ko` module and `VIDEO_IPU3_IMGU=y` links it built-in. Kconfig tests should confirm the symbol is hidden without X86, PCI, or VIDEO_DEV and that selected symbols are enabled when the option is selected.

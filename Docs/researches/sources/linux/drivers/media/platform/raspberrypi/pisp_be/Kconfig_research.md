# Research: sources/linux/drivers/media/platform/raspberrypi/pisp_be/Kconfig

## Purpose
This Kconfig file defines the tristate option for the Raspberry Pi PiSP Backend ISP driver.

## Important APIs/data structures
The key symbol is `VIDEO_RASPBERRYPI_PISP_BE`. It depends on V4L platform driver support, `VIDEO_DEV`, Raspberry Pi BCM2835 architecture or compile-test, and PM. It selects the V4L2 subdev API, media controller support, and vb2 DMA-contig memory support.

## Control flow
When the symbol is set to built-in or module, the corresponding child Makefile builds `pisp-be.o`. The help text documents the module name as `pisp-be`.

## Dependencies
The configuration depends on the V4L2/media framework, PM runtime infrastructure, and DMA-contiguous videobuf2 allocator. The architecture dependency restricts normal use to Raspberry Pi platforms while retaining compile-test coverage elsewhere.

## Integration points
This symbol gates `sources/linux/drivers/media/platform/raspberrypi/pisp_be/pisp_be.c` through the subdirectory Makefile. It also selects framework capabilities that the driver uses for video nodes, media graph entities, and DMA buffers.

## Risks
Missing `select` entries would surface as build failures for media controller, subdev, or vb2 symbols. Overly narrow dependencies would prevent compile-test coverage; overly broad dependencies could expose the driver without required PM or V4L2 infrastructure.

## Test/build signals
`CONFIG_VIDEO_RASPBERRYPI_PISP_BE=m` should build a `pisp-be` module. Configuration should only offer the symbol when the V4L2 platform/media dependencies are available.

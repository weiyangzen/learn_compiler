# Research: sources/linux/drivers/media/platform/amlogic/c3/isp/Kconfig

## Purpose
This Kconfig fragment exposes the Amlogic C3 Image Signal Processor pipeline driver as `VIDEO_C3_ISP`. The driver captures processed raw/YUV image output to memory through V4L2 and media-controller entities.

## Important APIs/Data Structures
The central symbol is `VIDEO_C3_ISP`, a tristate. It selects `MEDIA_CONTROLLER`, `V4L2_FWNODE`, `VIDEO_V4L2_SUBDEV_API`, `VIDEOBUF2_DMA_CONTIG`, `VIDEOBUF2_VMALLOC`, and `V4L2_ISP`.

## Control Flow
The option is visible when `ARCH_MESON` or `COMPILE_TEST` is enabled and requires `VIDEO_DEV` and `OF`. When selected as module or built-in, the ISP Makefile links the multi-object `c3-isp` driver.

## Dependencies
The dependency chain requires V4L2 core video support, device tree, and either Amlogic/Meson architecture support or compile-test coverage. Selected features match the driver's media graph, subdev API, fwnode parsing, capture DMA buffers, vmalloc-backed metadata buffers, and generic V4L2 ISP metadata support.

## Integration Points
This file is sourced by `amlogic/c3/Kconfig`. Its symbol is consumed by `amlogic/c3/isp/Makefile`, which builds capture, core, params, stats, resizer, and device objects into `c3-isp.o`.

## Risks
Missing selected dependencies would break compilation or runtime media graph registration. `COMPILE_TEST` increases build coverage but does not validate hardware-specific register behavior. The help text contains a minor spelling issue in "outputing" but no functional effect.

## Test/Build Signals
With dependencies satisfied, `CONFIG_VIDEO_C3_ISP=m` should compile a `c3-isp` module. Media controller and V4L2 subdev symbols should be available without additional manual selections.

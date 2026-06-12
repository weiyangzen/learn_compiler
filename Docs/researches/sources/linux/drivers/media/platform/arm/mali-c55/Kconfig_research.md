# Research: sources/linux/drivers/media/platform/arm/mali-c55/Kconfig

## Purpose
This Kconfig entry defines `CONFIG_VIDEO_MALI_C55`, the build option for Arm's Mali-C55 Image Signal Processor V4L2/media-controller driver.

## Important APIs/Data Structures
- `config VIDEO_MALI_C55` is a tristate option named "ARM Mali-C55 Image Signal Processor driver".
- Dependencies require `ARCH_VEXPRESS || ARCH_RENESAS || COMPILE_TEST`, `V4L_PLATFORM_DRIVERS`, `VIDEO_DEV`, and `OF`.
- Selected subsystems include `GENERIC_PHY_MIPI_DPHY`, `MEDIA_CONTROLLER`, `V4L2_FWNODE`, `V4L2_ISP`, `VIDEO_V4L2_SUBDEV_API`, `VIDEOBUF2_DMA_CONTIG`, and `VIDEOBUF2_VMALLOC`.

## Control Flow
When enabled as built-in or module, this symbol causes the subdirectory Makefile to link the Mali-C55 object list into `mali-c55.o`. The help text states the module name is `mali-c55`.

## Dependencies
The driver depends on OF-backed platform-device probing, V4L2 video-device support, media-controller graph support, V4L2 subdev APIs, ISP parameter/statistics helpers, and videobuf2 memory backends.

## Integration Points
- Feeds `obj-$(CONFIG_VIDEO_MALI_C55)` in the Mali-C55 Makefile.
- Ensures driver code can use selected media, V4L2, fwnode, ISP, and vb2 APIs without each source file selecting them independently.

## Risks
- The architecture dependency is narrow except under `COMPILE_TEST`; enabling on other real platforms requires Kconfig extension.
- Selecting both DMA-contig and vmalloc vb2 support increases dependency surface even if individual queues mostly use DMA-contig in the listed files.
- The driver source snapshot uses recent V4L2 ISP APIs, so older kernel configs may not provide the selected symbols.

## Test/Build Signals
No build was run for this report. `make olddefconfig` should resolve all selected symbols. `make M=drivers/media/platform/arm/mali-c55` with `CONFIG_VIDEO_MALI_C55=m` is the direct compile signal.

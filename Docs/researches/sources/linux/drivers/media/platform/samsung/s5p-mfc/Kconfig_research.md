# Research: sources/linux/drivers/media/platform/samsung/s5p-mfc/Kconfig

## Purpose
This Kconfig entry exposes the Samsung S5P MFC V4L2 codec driver as `VIDEO_SAMSUNG_S5P_MFC`. It controls whether the MFC driver can be built into the kernel, built as a module, or omitted.

## Important APIs/Data Structures
The important symbol is `config VIDEO_SAMSUNG_S5P_MFC`, declared as `tristate "Samsung S5P MFC Video Codec"`. The dependency set requires memory-to-memory V4L2 support through `V4L_MEM2MEM_DRIVERS`, generic video-device support through `VIDEO_DEV`, and either Samsung/Exynos architecture support or `COMPILE_TEST`. It selects `VIDEOBUF2_DMA_CONTIG`, matching the driver's use of contiguous DMA-backed videobuf2 queues.

## Control Flow
Kconfig evaluation determines if the driver appears in configuration menus and whether `CONFIG_VIDEO_SAMSUNG_S5P_MFC` is set. That setting is then consumed by the local `Makefile` to include or exclude the `s5p-mfc.o` composite object.

## Dependencies
The entry depends on the media subsystem, V4L2 mem2mem infrastructure, videobuf2 DMA-contig allocator, and SoC/platform coverage for S5PV210/Exynos or compile-test coverage.

## Integration Points
The symbol integrates with `drivers/media/platform/samsung/s5p-mfc/Makefile`, platform device matching in `s5p_mfc.c`, and module autoload/build systems that package `s5p-mfc`.

## Risks
If dependencies are too narrow, compile testing on non-Samsung architectures may miss regressions; if they are too broad, builds may fail due to unavailable platform or DMA assumptions. The help text mentions "MFC 5.1 and 6.x" while the listed source supports v7, v8, v10, and v12 variants, so the prompt shown to kernel configurators is stale.

## Test/Build Signals
Useful signals are `make oldconfig/menuconfig` visibility, successful `CONFIG_VIDEO_SAMSUNG_S5P_MFC=m` and `=y` builds, and no missing symbol errors for V4L2, videobuf2, DMA-contig, or platform-device APIs.

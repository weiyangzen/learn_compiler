# Research: sources/linux/drivers/media/platform/samsung/exynos4-is/Kconfig

## Purpose
This Kconfig file declares the Samsung S5P/Exynos4 camera subsystem configuration menu and its selectable drivers: common media helpers, FIMC/CAMIF, MIPI-CSIS, FIMC-LITE, FIMC-IS, and optional FIMC-IS ISP DMA capture support.

## Important APIs/data structures
The key symbols are `VIDEO_SAMSUNG_EXYNOS4_IS`, `VIDEO_EXYNOS4_IS_COMMON`, `VIDEO_S5P_FIMC`, `VIDEO_S5P_MIPI_CSIS`, `VIDEO_EXYNOS_FIMC_LITE`, `VIDEO_EXYNOS4_FIMC_IS`, and `VIDEO_EXYNOS4_ISP_DMA_CAPTURE`. The file encodes dependencies on V4L2, media controller, OF, common clock, I2C, DMA, regulator, generic PHY, firmware loader, and relevant SoC/compile-test symbols.

## Control flow
Kconfig evaluation first exposes the parent `VIDEO_SAMSUNG_EXYNOS4_IS` only when V4L platform drivers, video device support, OF, common clock support, and a compatible architecture or `COMPILE_TEST` are available. The child choices appear only under that parent. Selecting specific drivers pulls in helper symbols such as `VIDEO_EXYNOS4_IS_COMMON`, `VIDEOBUF2_DMA_CONTIG`, `V4L2_MEM2MEM_DEV`, `MFD_SYSCON`, `FW_LOADER`, and `V4L2_FWNODE`.

## Dependencies
The file depends on kernel Kconfig infrastructure and on symbol definitions from the media, I2C, regulator, PHY, firmware, DMA, and architecture Kconfig trees.

## Integration points
Its symbols control the object inclusion in the sibling `Makefile`. It also determines which subsystem pieces can be built as modules, including module names advertised in help text: `s5p-fimc`, `s5p-csis`, `exynos-fimc-lite`, and `exynos4-fimc-is`.

## Risks
Dependency errors here can expose drivers without required framework support or hide buildable drivers during `COMPILE_TEST`. Optional ISP DMA capture is a `bool` defaulting to `y` when FIMC-IS is enabled, which changes the object list and video-node surface by default.

## Test/build signals
Build signals include allmodconfig/allyesconfig coverage for the media Samsung platform drivers and targeted builds for each config symbol as built-in and module where allowed. Runtime signals are indirect: expected device nodes and media entities appear only when the configured driver and its dependencies are present.

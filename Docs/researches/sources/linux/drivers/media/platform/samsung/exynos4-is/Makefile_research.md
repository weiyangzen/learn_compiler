# Research: sources/linux/drivers/media/platform/samsung/exynos4-is/Makefile

## Purpose
This Makefile maps the Exynos4 camera subsystem Kconfig symbols to object files. It defines composite modules for FIMC, FIMC-LITE, MIPI-CSIS, common helpers, and FIMC-IS.

## Important APIs/data structures
The important variables are `s5p-fimc-objs`, `exynos-fimc-lite-objs`, `s5p-csis-objs`, `exynos4-is-common-objs`, and `exynos-fimc-is-objs`. The `obj-$(CONFIG_...)` lines bind these composites to Kconfig symbols. `CONFIG_VIDEO_EXYNOS4_ISP_DMA_CAPTURE` conditionally adds `fimc-isp-video.o` to the FIMC-IS module.

## Control flow
Kbuild expands the composite object lists based on enabled configs. If FIMC-IS is enabled, `fimc-is.o`, `fimc-isp.o`, `fimc-is-sensor.o`, `fimc-is-regs.o`, `fimc-is-param.o`, `fimc-is-errno.o`, and `fimc-is-i2c.o` are linked together. If ISP DMA capture is enabled, `fimc-isp-video.o` is appended before link.

## Dependencies
The Makefile depends on Kbuild composite-object rules and on the corresponding Kconfig symbols from `Kconfig`. It assumes sibling source files outside this work item exist for FIMC registers, media device registration, CSIS, FIMC-LITE, and ISP subdev/video implementation.

## Integration points
This is the build integration point for all listed Exynos4-IS files. It determines that `common.c` can be built as a separate `exynos4-is-common` object while FIMC-IS and FIMC host drivers are separate modules/objects.

## Risks
Missing an object here creates unresolved symbols even if the source is correct. Conditional inclusion of `fimc-isp-video.o` means APIs used behind `CONFIG_VIDEO_EXYNOS4_ISP_DMA_CAPTURE` must remain guarded consistently in headers and implementation.

## Test/build signals
The main signals are successful `make M=drivers/media/platform/samsung/exynos4-is` style module builds across config combinations: FIMC only, FIMC-IS only, common helper selected, and FIMC-IS with and without ISP DMA capture.

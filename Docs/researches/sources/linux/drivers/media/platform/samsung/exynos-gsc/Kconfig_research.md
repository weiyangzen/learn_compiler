# Research: sources/linux/drivers/media/platform/samsung/exynos-gsc/Kconfig

## Purpose

This file defines the kernel configuration symbol for the Samsung Exynos G-Scaler V4L2 mem2mem driver. It exposes the driver as a tristate option and declares the media, architecture, and buffer-management dependencies needed to build it.

## Important APIs/Data Structures

- `config VIDEO_SAMSUNG_EXYNOS_GSC` is the selectable build symbol.
- The symbol is `tristate`, allowing built-in, module, or disabled builds.
- Dependencies include `V4L_MEM2MEM_DRIVERS`, `VIDEO_DEV`, and `ARCH_EXYNOS || COMPILE_TEST`.
- Selects include `VIDEOBUF2_DMA_CONTIG` and `V4L2_MEM2MEM_DEV`.

## Control Flow

When the user or defconfig enables this symbol, kbuild uses `exynos-gsc/Makefile` to link `gsc-core.o`, `gsc-m2m.o`, and `gsc-regs.o` into `exynos-gsc.o`. Disabled dependencies hide or prevent the option from being selected.

## Dependencies

The driver requires V4L2 video-device support, mem2mem framework support, contiguous DMA vb2 memory operations, and either Exynos architecture or compile-test coverage.

## Integration Points

This symbol gates the GSC child Makefile. It is included from `drivers/media/platform/samsung/Kconfig`, placing it under the Samsung media platform drivers menu.

## Risks

Missing dependency declarations can create build failures on non-Exynos compile-test configurations. Overly strict dependencies would reduce test coverage and hide portability issues. The driver assumes DMA-contiguous vb2 support because buffer addresses are programmed directly into hardware.

## Test/Build Signals

Configuration signals include successful selection as built-in or module. Build signals include generation of `exynos-gsc.o` and successful compilation of the GSC core, mem2mem, and register files under Exynos or `COMPILE_TEST`.

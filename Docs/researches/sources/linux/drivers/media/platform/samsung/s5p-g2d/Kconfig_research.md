# Research: sources/linux/drivers/media/platform/samsung/s5p-g2d/Kconfig

## Purpose
This Kconfig entry exposes the Samsung S5P/Exynos G2D 2D graphics accelerator as `VIDEO_SAMSUNG_S5P_G2D`.

## Important APIs/Data Structures
The key configuration symbol is `VIDEO_SAMSUNG_S5P_G2D`, a tristate option. It selects `VIDEOBUF2_DMA_CONTIG` and `V4L2_MEM2MEM_DEV`.

## Control Flow
There is no runtime control flow. At configuration time, the symbol enables the Makefile object for the G2D V4L2 mem2mem driver when dependencies are satisfied.

## Dependencies
The option depends on `V4L_MEM2MEM_DRIVERS`, `VIDEO_DEV`, and one of `ARCH_S5PV210`, `ARCH_EXYNOS`, or `COMPILE_TEST`.

## Integration Points
The Makefile consumes this symbol to build `s5p-g2d.o`, which links `g2d.o` and `g2d-hw.o`. The selected symbols provide the vb2 DMA-contig allocator and V4L2 mem2mem framework used by the C files.

## Risks
If the architecture dependency or selected mem2mem/vb2 support changes, the driver may disappear from build coverage. Compile-test support is important because this is hardware-specific code.

## Test/Build Signals
Enabling this option should compile the G2D driver objects and expose the platform driver for compatible Device Tree nodes.

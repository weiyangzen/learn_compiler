# Research: sources/linux/drivers/media/platform/st/sti/bdisp/Kconfig

## Purpose
`drivers/media/platform/st/sti/bdisp/Kconfig` defines the configuration symbol for the STMicroelectronics BDISP 2D blitter V4L2 mem2mem driver.

## Important APIs/Data Structures
- `config VIDEO_STI_BDISP` is a tristate option named `STMicroelectronics BDISP 2D blitter driver`.
- It depends on `V4L_MEM2MEM_DRIVERS`, `VIDEO_DEV`, and `ARCH_STI || COMPILE_TEST`.
- It selects `VIDEOBUF2_DMA_CONTIG` and `V4L2_MEM2MEM_DEV`.

## Control Flow
There is no runtime flow. During configuration, the symbol becomes available only when media mem2mem, video device support, and either STi architecture or compile-test mode are enabled. Selecting it pulls in the required vb2 DMA-contig and V4L2 mem2mem support.

## Dependencies
The symbol depends on the V4L2 media framework, mem2mem infrastructure, contiguous DMA videobuf2 support, and STi platform availability or compile-test coverage.

## Integration Points
The BDISP Makefile uses `CONFIG_VIDEO_STI_BDISP` to build `bdisp.o`. Source files such as `bdisp-debug.c`, `bdisp-hw.c`, and `bdisp-v4l2.c` rely on the selected media support.

## Risks
Missing dependency coverage could allow builds without needed V4L2/vb2 APIs. Overly strict architecture gating would reduce compile-test coverage; overly loose gating could expose runtime-inapplicable drivers.

## Test/Build Signals
Configuration tests should verify the symbol appears on `ARCH_STI` and under `COMPILE_TEST`. Build tests should confirm that enabling `VIDEO_STI_BDISP=m/y` builds the BDISP object and pulls in vb2 DMA-contig and V4L2 mem2mem dependencies.

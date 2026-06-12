# Research: sources/linux/drivers/staging/media/meson/vdec/Kconfig

## Purpose
This Kconfig entry exposes the staging Amlogic Meson video decoder mem2mem driver as `CONFIG_VIDEO_MESON_VDEC`.

## Important APIs/Data Structures
- `config VIDEO_MESON_VDEC` is a tristate option for the Amlogic video decoder driver.
- Dependencies require `VIDEO_DEV`, DMA support, and either Meson architecture or compile-test builds.
- Selected symbols pull in contiguous VB2 DMA memory, V4L2 mem2mem support, and Meson canvas support.

## Control Flow
Kconfig decides whether the multi-object `meson-vdec` driver is built. It also ensures required V4L2 buffer, mem2mem, and canvas infrastructure is enabled.

## Dependencies
The driver depends on V4L2 core, DMA-capable memory, `ARCH_MESON` hardware or compile-test mode, `VIDEOBUF2_DMA_CONTIG`, `V4L2_MEM2MEM_DEV`, and `MESON_CANVAS`.

## Integration Points
The sibling Makefile consumes `CONFIG_VIDEO_MESON_VDEC`. The selected dependencies map directly to queue allocation, mem2mem scheduling, and canvas programming visible in the C files.

## Risks
Compile-test can build code for non-Meson architectures, but real runtime still requires Meson DOS/VDEC/ESParser hardware, clocks, resets, IRQs, and canvas provider. As a staging driver, supported codec set and hardware revisions are constrained by platform data outside this file.

## Test/Build Signals
A kernel config with this symbol enabled should build `meson-vdec.o` from all listed objects. Runtime signal is a registered Amlogic V4L2 mem2mem decoder device on compatible Meson SoCs.

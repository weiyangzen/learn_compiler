# Research: sources/linux/drivers/media/platform/chips-media/coda/Kconfig

## Purpose
This Kconfig file declares options for the Chips&Media Coda multi-standard codec IP driver and the i.MX VDOA helper.

## Important APIs/data structures
The main symbol is `VIDEO_CODA`, a tristate option for Coda VPU support. It selects SRAM, DMA-contig and vmalloc vb2 backends, V4L2 JPEG helper, V4L2 mem2mem device support, and generic allocator support. `VIDEO_IMX_VDOA` is a `def_tristate` helper enabled with `VIDEO_CODA` on `SOC_IMX6Q` or `COMPILE_TEST`.

## Control flow
Kconfig exposes Coda when memory-to-memory V4L2 drivers, V4L2 video device support, OF, and either i.MX architecture or compile testing are enabled. Selecting Coda can automatically select VDOA under the default condition.

## Dependencies
`VIDEO_CODA` depends on `V4L_MEM2MEM_DRIVERS`, `VIDEO_DEV`, `OF`, and `ARCH_MXC || COMPILE_TEST`. The selected helpers match codec-driver needs for SRAM allocation, buffer memory, JPEG parsing/metadata, and mem2mem scheduling.

## Integration points
The symbols feed `sources/linux/drivers/media/platform/chips-media/coda/Makefile`, which builds `coda-vpu.o` and optionally `imx-vdoa.o`. The help text identifies H.264, MPEG-4, and other video formats as supported by Coda IPs.

## Risks
This file only gates compilation; runtime still needs SoC-specific device-tree nodes, firmware/bitstream expectations from the Coda driver, and platform memory resources. `VIDEO_IMX_VDOA` defaulting on compile test can expose build issues outside native i.MX6Q hardware.

## Test/build signals
Expected configuration signals are `CONFIG_VIDEO_CODA=y/m` and, when applicable, `CONFIG_VIDEO_IMX_VDOA=y/m`. Build should compile the Coda composite object list and optional VDOA object from the child Makefile.

# Research: sources/linux/drivers/media/test-drivers/vimc/Kconfig

## Purpose
`vimc/Kconfig` declares the build-time configuration option for the Virtual Media Controller driver. It exposes `VIDEO_VIMC` as a tristate media test driver that emulates a media-controller topology.

## Important APIs and Data Structures
The key symbol is `VIDEO_VIMC`. It depends on `VIDEO_DEV` and selects `FONT_SUPPORT`, `FONT_8x16`, `MEDIA_CONTROLLER`, `VIDEO_V4L2_SUBDEV_API`, `VIDEOBUF2_VMALLOC`, `VIDEOBUF2_DMA_CONTIG`, and `VIDEO_V4L2_TPG`.

## Control Flow
Kconfig selection determines whether the VIMC objects in the Makefile are built into the kernel, built as a module, or omitted. The selected dependencies ensure that VIMC's subdevs, media graph, test pattern generator, fonts, and buffer allocators are available.

## Dependencies
The config depends directly on V4L2 video-device support and selects media-controller and helper libraries used by `vimc-core.c`, capture nodes, sensors, and processing subdevices.

## Integration Points
This symbol gates `obj-$(CONFIG_VIDEO_VIMC) += vimc.o` in the VIMC Makefile and appears under media test-driver configuration menus. It enables a virtual topology that userspace can inspect and stream from.

## Risks
Because this option selects both vmalloc and dma-contig vb2 backends, build environments need those dependencies available. The help text says the topology is hard-coded, so tests relying on dynamic topology configuration should not expect it.

## Test and Build Signals
Build signals are `CONFIG_VIDEO_VIMC=m` or `y` producing `vimc.o` from all listed VIMC objects. Runtime signals include module load, media device registration, subdev nodes, and successful capture from the virtual graph.

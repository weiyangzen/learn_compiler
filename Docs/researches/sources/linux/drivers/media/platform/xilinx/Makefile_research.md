# Research: sources/linux/drivers/media/platform/xilinx/Makefile

## Purpose
This Makefile maps Xilinx media Kconfig symbols to kernel objects and defines the composite `xilinx-video` module object list.

## Important APIs/data structures
`xilinx-video-objs` aggregates `xilinx-dma.o`, `xilinx-vip.o`, and `xilinx-vipp.o`. `obj-$(CONFIG_VIDEO_XILINX*)` entries control module or built-in compilation for the composite driver, CSI-2 Rx subsystem, TPG, and VTC.

## Control flow
There is no runtime control flow. The build system expands the `obj-*` lines according to Kconfig values, compiling either built-in objects or loadable modules.

## Dependencies
The Makefile depends on the local Kconfig symbols and on the source files in the same directory. The composite object ordering establishes that DMA, VIP helpers, and VIPP graph code link into one `xilinx-video` module.

## Integration points
The file integrates with the kernel kbuild system. Its object names are the build-side counterpart to module/platform-driver declarations in the Xilinx source files.

## Risks
Missing an object from `xilinx-video-objs` would create unresolved symbols for the composite driver. Adding a new subdriver requires both Kconfig and Makefile updates or it will never build.

## Test/build signals
Successful builds with `CONFIG_VIDEO_XILINX=m/y`, `CONFIG_VIDEO_XILINX_CSI2RXSS`, `CONFIG_VIDEO_XILINX_TPG`, and `CONFIG_VIDEO_XILINX_VTC` validate the mapping. Link errors would point to incorrect object aggregation or Kconfig gating.

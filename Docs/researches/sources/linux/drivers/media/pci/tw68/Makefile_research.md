# Research: sources/linux/drivers/media/pci/tw68/Makefile

## Purpose
This Makefile defines the object composition for the TW68 V4L2 capture driver.

## Important APIs/data structures
`tw68-objs` lists `tw68-core.o`, `tw68-video.o`, and `tw68-risc.o`. `obj-$(CONFIG_VIDEO_TW68)` links them into the composite `tw68.o` driver when configured.

## Control flow
There is no runtime control flow. Kbuild compiles the three objects and links them as one driver.

## Dependencies
The Makefile depends on the local Kconfig symbol and on the presence of the three matching source files.

## Integration points
It connects the PCI/core layer, V4L2/vb2 video layer, and RISC DMA-program generator into a single loadable or built-in driver.

## Risks
Omitting `tw68-risc.o` would break buffer preparation, while omitting `tw68-video.o` would break probe-time video initialization. Adding new source without updating this file can leave code unlinked.

## Test/build signals
The expected build signal is successful creation of `tw68.o` with no unresolved references among core, video, and RISC helpers.

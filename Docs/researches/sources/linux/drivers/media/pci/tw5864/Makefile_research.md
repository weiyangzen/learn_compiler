# Research: sources/linux/drivers/media/pci/tw5864/Makefile

## Purpose
This Makefile declares how the TW5864 driver is assembled from its local object files.

## Important APIs/data structures
The build variable `tw5864-objs` lists `tw5864-core.o`, `tw5864-video.o`, `tw5864-h264.o`, and `tw5864-util.o`. `obj-$(CONFIG_VIDEO_TW5864)` makes those objects part of the `tw5864.o` driver when the Kconfig symbol is enabled.

## Control flow
There is no runtime control flow. Kbuild first compiles the component objects and then links them into the composite `tw5864.o` module or built-in object.

## Dependencies
The Makefile depends on `CONFIG_VIDEO_TW5864` from the local Kconfig and on the source files matching the object list. The object order also matters for static initialization only insofar as all referenced symbols are linked into the final module.

## Integration points
This file connects Kconfig selection to the core PCI probe code, V4L2 video code, H.264 header generator, and indirect-register helper implementation.

## Risks
Forgetting a source file here would produce unresolved symbols, such as missing H.264 header helpers or indirect register accessors. Adding objects without updating dependencies in Kconfig could produce missing subsystem symbols.

## Test/build signals
The expected build signal is a successful `tw5864.o` link containing all four object files when `CONFIG_VIDEO_TW5864` is enabled.

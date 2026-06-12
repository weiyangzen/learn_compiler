# Research: sources/linux/drivers/media/platform/st/sti/bdisp/Makefile

## Purpose
`drivers/media/platform/st/sti/bdisp/Makefile` defines how the STi BDISP driver is built.

## Important APIs/Data Structures
- `obj-$(CONFIG_VIDEO_STI_BDISP) += bdisp.o` builds the driver when the Kconfig symbol is enabled.
- `bdisp-objs := bdisp-v4l2.o bdisp-hw.o bdisp-debug.o` links the V4L2, hardware, and debugfs pieces into the composite object.

## Control Flow
Kbuild creates `bdisp.o` from the listed component objects when `CONFIG_VIDEO_STI_BDISP` is `y` or `m`. There is no runtime logic in the Makefile.

## Dependencies
The Makefile depends on `VIDEO_STI_BDISP` from the local Kconfig and on the three source files named in `bdisp-objs`.

## Integration Points
This file connects the BDISP Kconfig symbol to `bdisp-debug.c` and the unlisted but required `bdisp-v4l2.c` and `bdisp-hw.c` implementation files. It integrates with the parent ST/STi Makefiles through directory traversal.

## Risks
Omitting a component object would compile but lose functionality at link or runtime. Renaming source files without updating `bdisp-objs` would break builds. Debugfs code is always part of the composite object when BDISP is built.

## Test/Build Signals
Building with `CONFIG_VIDEO_STI_BDISP=m` should produce `bdisp.ko` containing all three component objects. Link errors would indicate missing symbols across the V4L2, hardware, and debugfs pieces.

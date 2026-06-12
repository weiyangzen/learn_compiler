# Research: sources/linux/drivers/media/platform/nxp/imx-jpeg/Makefile

## Purpose

This Makefile builds the i.MX JPEG encoder/decoder driver from its hardware-helper and V4L2 core objects.

## Important APIs/Data Structures

- `mxc-jpeg-encdec-objs := mxc-jpeg-hw.o mxc-jpeg.o` defines a multi-object module/built-in unit.
- `obj-$(CONFIG_VIDEO_IMX8_JPEG) += mxc-jpeg-encdec.o` connects the Kconfig symbol to the combined target.

## Control Flow

There is no runtime flow. Kbuild first compiles `mxc-jpeg-hw.c` and `mxc-jpeg.c`, then links them into `mxc-jpeg-encdec.o` when `CONFIG_VIDEO_IMX8_JPEG` is enabled.

## Dependencies

It depends on the sibling Kconfig symbol and the two source files sharing declarations through `mxc-jpeg.h` and `mxc-jpeg-hw.h`.

## Integration Points

The combined target means module parameters and module metadata in `mxc-jpeg.c` represent the whole encoder/decoder module, while register helper functions from `mxc-jpeg-hw.c` are linked privately into the same object.

## Risks

Adding a new helper C file without updating `mxc-jpeg-encdec-objs` will cause unresolved symbols. Renaming the target changes the module name, which is referenced by the source comment for debug module parameters.

## Test/Build Signals

With `CONFIG_VIDEO_IMX8_JPEG=y`, both objects should link into the kernel. With `CONFIG_VIDEO_IMX8_JPEG=m`, Kbuild should produce a single `mxc-jpeg-encdec.ko` module containing both hardware helpers and platform-driver registration.

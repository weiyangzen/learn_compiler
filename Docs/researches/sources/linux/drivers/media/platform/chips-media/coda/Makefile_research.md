# Research: sources/linux/drivers/media/platform/chips-media/coda/Makefile

## Purpose
This Makefile defines the composite Coda VPU object and the optional i.MX VDOA object for the Chips&Media Coda subdirectory.

## Important APIs/data structures
`coda-vpu-objs` lists the component objects: `coda-common.o`, `coda-bit.o`, `coda-gdi.o`, `coda-h264.o`, `coda-mpeg2.o`, `coda-mpeg4.o`, and `coda-jpeg.o`. `obj-$(CONFIG_VIDEO_CODA)` builds the composite `coda-vpu.o`; `obj-$(CONFIG_VIDEO_IMX_VDOA)` builds `imx-vdoa.o`.

## Control flow
kbuild links the listed component objects into `coda-vpu.o` only when `CONFIG_VIDEO_CODA` is enabled. VDOA is independently controlled by `CONFIG_VIDEO_IMX_VDOA`.

## Dependencies
The rules depend on Kconfig symbols from `coda/Kconfig` and on source files outside this listed subset. The component names imply codec helpers for common core, bitstream processing, graphics/data interface, H.264, MPEG-2, MPEG-4, and JPEG.

## Integration points
The parent Chips&Media Makefile descends into this directory unconditionally, while this file gates actual object emission. The composite object is the build artifact used by the Coda platform codec driver.

## Risks
Any missing component source file breaks `VIDEO_CODA` builds. Adding or removing codec support requires keeping `coda-vpu-objs` synchronized with source files and exported symbols.

## Test/build signals
With `CONFIG_VIDEO_CODA=m`, kbuild should produce a `coda-vpu.ko` module from the composite objects. With `CONFIG_VIDEO_IMX_VDOA=m`, it should also produce `imx-vdoa.ko`.

# Research: sources/linux/drivers/staging/media/sunxi/cedrus/Makefile

## Purpose
This Makefile defines the object composition for the Cedrus VPU module.

## Important APIs/Data Structures
- `obj-$(CONFIG_VIDEO_SUNXI_CEDRUS) += sunxi-cedrus.o`
- `sunxi-cedrus-y` includes core, video, hardware, dispatcher, and MPEG2/H.264/H.265/VP8 codec files.

## Control Flow
Kbuild links all listed objects into one module or built-in object when `VIDEO_SUNXI_CEDRUS` is enabled.

## Dependencies
The object list assumes cross-file symbols such as `cedrus_ioctl_ops`, `cedrus_device_run`, `cedrus_hw_probe`, and `cedrus_dec_ops_*` are all present.

## Integration Points
The parent Sunxi Makefile descends into this directory. The resulting module name matches the Kconfig help text.

## Risks
Forgetting to add a new codec implementation here would leave declared extern ops unresolved or unused. Removing an object can break linking even if the source still compiles individually.

## Test/Build Signals
A successful build of `sunxi-cedrus.o` verifies that all codec operation tables and shared helper symbols resolve.

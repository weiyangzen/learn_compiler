# Research: sources/linux/drivers/media/platform/rockchip/rkvdec/Makefile

## Purpose

This Makefile describes how the Rockchip Video Decoder driver is compiled. It maps the Kconfig symbol `CONFIG_VIDEO_ROCKCHIP_VDEC` to a composite object named `rockchip-vdec.o` and lists all C object files that make up that composite driver.

## Important APIs/Data Structures

- `obj-$(CONFIG_VIDEO_ROCKCHIP_VDEC) += rockchip-vdec.o` adds the driver object to the kernel build when the Kconfig symbol is enabled.
- `rockchip-vdec-y += ...` defines the object list linked into the composite driver.
- Listed objects include the core driver (`rkvdec.o`), codec helpers (`rkvdec-cabac.o`, `rkvdec-h264-common.o`, `rkvdec-hevc-common.o`), codec frontends (`rkvdec-h264.o`, `rkvdec-hevc.o`, `rkvdec-vp9.o`), reference-counted buffer support (`rkvdec-rcb.o`), and hardware-generation-specific H.264/HEVC implementations for VDPU381 and VDPU383.

## Control Flow

There is no runtime flow in the Makefile. Build flow is:

- Kbuild evaluates `CONFIG_VIDEO_ROCKCHIP_VDEC`.
- If the symbol is enabled, Kbuild builds `rockchip-vdec.o`.
- Kbuild links all objects in `rockchip-vdec-y` into that composite object.
- Depending on the Kconfig tristate value, the composite object is linked built-in or emitted as a module.

## Dependencies

- Depends directly on the Kconfig symbol defined in the same directory's `Kconfig`.
- Depends on all listed source files being present with matching `.c` implementations.
- Relies on Kbuild composite-object semantics for the `rockchip-vdec-y` variable.
- Build success also relies on the subsystems selected by Kconfig, such as V4L2 mem2mem, VB2, and codec helper APIs.

## Integration Points

- This file is the build bridge between Kconfig and the rkvdec source files.
- The composite target name aligns with the Kconfig help text module name `rockchip-vdec`.
- Hardware-generation files are integrated side by side with common codec logic, indicating runtime driver code likely selects implementations by compatible hardware information.
- Adding or removing codec or hardware backend support requires updating this object list.

## Risks

- Omitting an object that provides referenced symbols will cause link failures when the driver is enabled.
- Keeping stale objects in the list after deleting or renaming source files will cause build failures.
- Adding new codec support only in source without updating this Makefile leaves the code unbuilt.
- The object list currently includes HEVC files even though the adjacent Kconfig selects H.264 and VP9 helpers only; any HEVC-specific external dependencies must be satisfied elsewhere or by generic media headers.

## Test/Build Signals

- With `CONFIG_VIDEO_ROCKCHIP_VDEC=m`, Kbuild should compile every listed object and link them into `rockchip-vdec.ko`.
- With `CONFIG_VIDEO_ROCKCHIP_VDEC=y`, the same composite object should be linked built-in.
- A clean build should show no missing object-file, unresolved-symbol, or duplicate-symbol errors from the listed components.
- Build-system changes can be validated by touching one listed source file and confirming Kbuild rebuilds the composite driver.

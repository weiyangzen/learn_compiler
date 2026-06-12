# Research: sources/linux/drivers/media/platform/renesas/rzv2h-ivc/Makefile

## Purpose

This Makefile defines the composite build object for the RZ/V2H(P) Input Video Control block driver.

## Important APIs/Data Structures

- `rzv2h-ivc-y := rzv2h-ivc-dev.o rzv2h-ivc-subdev.o rzv2h-ivc-video.o` lists the implementation objects linked into one driver.
- `obj-$(CONFIG_VIDEO_RZV2H_IVC) += rzv2h-ivc.o` connects the composite object to the Kconfig option.

## Control Flow

There is no runtime flow. Kbuild compiles and links the listed objects when `CONFIG_VIDEO_RZV2H_IVC` is enabled.

## Dependencies

The file depends on Kbuild composite-object semantics and the adjacent Kconfig symbol. The listed object files share internal declarations through the IVC header included by `rzv2h-ivc-dev.c`.

## Integration Points

It integrates device lifecycle code, subdevice code, and video queue code into a single module named `rzv2h-ivc`, matching the Kconfig help text and platform driver module metadata.

## Risks

Removing or renaming any implementation file without updating this Makefile causes missing objects or unresolved symbols. Adding exported helpers in a new file requires updating `rzv2h-ivc-y`.

## Test/Build Signals

Build signals are successful creation of `rzv2h-ivc.o` and, for module builds, `rzv2h-ivc.ko`, with all cross-object references resolved.

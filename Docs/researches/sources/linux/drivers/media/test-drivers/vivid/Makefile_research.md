# Research: sources/linux/drivers/media/test-drivers/vivid/Makefile

## Purpose
The vivid `Makefile` defines the object composition of the `vivid` driver module or built-in object. It lists the core vivid components and conditionally adds CEC and OSD support objects based on Kconfig symbols.

## Important APIs/Data Structures
`vivid-objs` aggregates the object files linked into `vivid.o`, including core, controls, common video code, VBI generation, capture/output paths, kthreads, radio, RDS, SDR, metadata, and touch support. Conditional additions are `vivid-cec.o` for `CONFIG_VIDEO_VIVID_CEC=y` and `vivid-osd.o` for `CONFIG_VIDEO_VIVID_OSD=y`.

`obj-$(CONFIG_VIDEO_VIVID) += vivid.o` hooks the aggregate object into the kernel build.

## Control Flow
There is no runtime control flow. At build time, Kbuild expands `vivid-objs`, compiles the listed objects, and links them into `vivid.o` when `CONFIG_VIDEO_VIVID` is enabled.

## Dependencies
The file depends on Kbuild syntax and Kconfig symbols from the local `Kconfig`. Source-level dependencies are represented by the object list.

## Integration Points
`vivid-core.c` includes headers for many sibling objects listed here. `vivid-cec.c` and `vivid-osd.c` are only linked when their corresponding features are enabled.

## Risks
Omitting an object from `vivid-objs` can cause missing symbols at link time or disabled runtime functionality. Adding conditionally referenced objects without matching Kconfig guards can break configurations.

## Test/Build Signals
Build signals include successful linking for `CONFIG_VIDEO_VIVID=y` and `m`, plus variants with CEC and OSD enabled or disabled. Link failures are the main indicator of stale object membership.

# Research: sources/linux/drivers/media/platform/amlogic/Makefile

## Purpose
This Makefile descends into Amlogic media platform driver subdirectories. It is the build-side counterpart to the Amlogic Kconfig include hub.

## Important APIs/Data Structures
The only build variables are unconditional `obj-y` directory entries for `c3/` and `meson-ge2d/`.

## Control Flow
Kbuild enters both child directories whenever the parent media platform directory is traversed. Actual object generation is deferred to child Makefiles and their `CONFIG_*` guards.

## Dependencies
The file depends on Kbuild directory recursion. It assumes child directories provide their own Makefiles and correctly guard objects by Kconfig symbols.

## Integration Points
The `c3/` entry reaches `drivers/media/platform/amlogic/c3/Makefile`, which then reaches the ISP Makefile researched in this group. The file is reached from the top-level media platform Makefile.

## Risks
Unconditional directory descent means a broken child Makefile can affect builds even when a specific driver is disabled. Directory list and Kconfig source list should remain synchronized.

## Test/Build Signals
Successful media platform builds should traverse this directory without building disabled Amlogic objects. Enabling `CONFIG_VIDEO_C3_ISP` should produce `c3-isp.o` through the nested `c3/isp/` Makefile.

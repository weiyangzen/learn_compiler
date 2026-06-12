# Research: sources/linux/drivers/video/fbdev/omap2/Makefile

## Purpose
This Makefile delegates all OMAP2+ fbdev building to the `omapfb/` subdirectory.

## Important APIs/Data Structures
The only build rule is `obj-y += omapfb/`, which unconditionally descends into `drivers/video/fbdev/omap2/omapfb/` when this parent directory is included by the kernel build.

## Control Flow
There is no runtime control flow. During Kbuild traversal, the directory-level object list includes the `omapfb` subdirectory, where actual object selection is guarded by Kconfig symbols.

## Dependencies
It depends on Kbuild's recursive directory handling. Configuration gating is not in this file; it is in the nested Makefiles and Kconfig files.

## Integration Points
This file connects the parent fbdev build tree to OMAP2 framebuffer, DSS, display, panel, connector, and encoder objects defined below `omapfb/`.

## Risks
Because the subdirectory is always visited, incorrect nested guards could accidentally compile code for unsupported configurations. The file itself is intentionally minimal and relies on child Makefiles for precision.

## Test/Build Signals
Build tracing should show Kbuild entering `omap2/omapfb/`. Actual object compilation depends on symbols such as `CONFIG_FB_OMAP2` and the display-driver options.

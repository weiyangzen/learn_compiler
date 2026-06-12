# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/Makefile

## Purpose
This Makefile selects the OMAP2 fbdev core, VRFB helper, DSS subdirectory, and display-driver subdirectory for Kbuild.

## Important APIs/Data Structures
Rules include `obj-$(CONFIG_OMAP2_VRFB) += vrfb.o`, unconditional descent into `dss/` and `displays/`, and `obj-$(CONFIG_FB_OMAP2) += omap2fb.o`. The `omap2fb-y` composite object consists of `omapfb-main.o`, `omapfb-sysfs.o`, and `omapfb-ioctl.o`.

## Control Flow
There is no runtime control flow. Kbuild always descends into DSS and display directories, while object compilation inside those directories is controlled by configuration symbols.

## Dependencies
The file depends on `CONFIG_OMAP2_VRFB`, `CONFIG_FB_OMAP2`, and the child Makefiles for DSS and displays. The composite `omap2fb.o` requires the three listed source objects.

## Integration Points
This is the build bridge between the OMAP2 Kconfig choices and the actual fbdev core/display driver object files. Display connector and panel reports in this work item are selected through `displays/Makefile`.

## Risks
Unconditional directory descent means stale child build rules can be reached during compile-test builds. The composite object list must stay in sync with the OMAP2 fbdev core source files.

## Test/Build Signals
With `CONFIG_FB_OMAP2=y/m`, build output should include `omapfb-main.o`, `omapfb-sysfs.o`, `omapfb-ioctl.o`, and the linked `omap2fb.o`. With `CONFIG_OMAP2_VRFB`, `vrfb.o` should also build.

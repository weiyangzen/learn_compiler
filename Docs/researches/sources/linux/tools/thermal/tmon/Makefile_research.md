# Research: sources/linux/tools/thermal/tmon/Makefile

## Purpose
This Makefile builds and installs `tmon`, an ncurses-based thermal monitoring/control tool.

## Important APIs/Data Structures
Important variables include `VERSION`, `TARGET`, `WARNFLAGS`, `CFLAGS`, `PKG_CONFIG`, `TMON_LIBS`, `OBJS`, and install paths. The object list is `tmon.o tui.o sysfs.o pid.o`.

## Control Flow
The Makefile includes `../../build/Build.include` for `cc-option`, selects optimization and stack protector flags when supported, discovers ncurses/panel flags through pkg-config, links the target with math, pthread, panel, and ncurses libraries, and provides install/uninstall/clean/valgrind/dist targets.

## Dependencies
It depends on a compiler, pkg-config, ncurses/panel development files, libm, pthreads, and kernel tools build helpers. Static builds may request static pkg-config libs.

## Integration Points
`sysfs.c` and `pid.c` from this work item are part of the linked object set. The Makefile installs `tmon` under `$(INSTALL_ROOT)/usr/bin`.

## Risks
Pkg-config fallback may choose non-wide ncurses or plain `-lpanel -lncurses`, depending on environment. `-Wimplicit-int` is a warning option retained for old C behavior and can interact with modern compilers. The `dist` target creates a git tag as a side effect.

## Test/Build Signals
Successful `make` links `tmon`. `make valgrind` runs a memory-check recipe, and `make clean` removes the target and objects.

# Research: sources/linux/fs/resctrl/Makefile

## Purpose
This Makefile selects the object files for the resctrl filesystem based on Kconfig options and adjusts monitor object include paths for trace header generation.

## Important APIs/data structures
The build rules add `rdtgroup.o`, `ctrlmondata.o`, and `monitor.o` when `CONFIG_RESCTRL_FS` is enabled. They add `pseudo_lock.o` when `CONFIG_RESCTRL_FS_PSEUDO_LOCK` is enabled. `CFLAGS_monitor.o = -I$(src)` is a per-object flag for recursive `define_trace.h` inclusion.

## Control flow
Kbuild expands `obj-$(CONFIG_RESCTRL_FS)` and `obj-$(CONFIG_RESCTRL_FS_PSEUDO_LOCK)` according to the resolved configuration. The monitor object is compiled with the local source directory on the include path.

## Dependencies
It depends on the symbols defined in `fs/resctrl/Kconfig`, core Kbuild object selection, and tracepoint include mechanics for `monitor.o`.

## Integration points
The selected objects implement the resctrl mount, control/monitor data files, monitoring logic, and optional pseudo-lock feature. This Makefile is the build bridge from configuration to those implementation files.

## Risks
Omitting `monitor.o` or its include flag can break tracepoint compilation. Enabling `pseudo_lock.o` without the matching config dependency would introduce unresolved feature assumptions.

## Test/build signals
Build `CONFIG_RESCTRL_FS=y` and `CONFIG_RESCTRL_FS_PSEUDO_LOCK=y` combinations to verify object selection. Trace build failures in `monitor.o` are the main signal for include-path regressions.

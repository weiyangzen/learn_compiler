# Research: sources/linux/drivers/input/serio/Makefile

## Purpose
Maps serio Kconfig symbols to compiled object files for the input serio driver directory. It is the build glue between configuration and driver sources.

## Important APIs/Data Structures
This is kbuild data. It uses `obj-$(CONFIG_SYMBOL) += object.o` assignments for the serio core and individual drivers, including `serio.o`, `i8042.o`, `ambakmi.o`, `gscps2.o`, `ams_delta_serio.o`, `altera_ps2.o`, `arc_ps2.o`, and `apbps2.o`.

## Control Flow
During kernel build, kbuild expands each `obj-$(CONFIG_...)` line depending on whether the symbol is built-in, modular, or disabled. Enabled objects are compiled and linked into the built-in image or module set.

## Dependencies
Depends on the Kconfig symbols defined in the local `Kconfig` and elsewhere. The object names must match C source filenames in this directory.

## Integration Points
For this work item, it wires `CONFIG_SERIO_AMBAKMI` to `ambakmi.o`, `CONFIG_SERIO_GSCPS2` to `gscps2.o`, `CONFIG_SERIO_AMS_DELTA` to `ams_delta_serio.o`, `CONFIG_SERIO_ALTERA_PS2` to `altera_ps2.o`, `CONFIG_SERIO_ARC_PS2` to `arc_ps2.o`, and `CONFIG_SERIO_APBPS2` to `apbps2.o`.

## Risks
Missing or misspelled object mappings make valid Kconfig selections produce no driver. Stale mappings can reference deleted sources or fail modular builds. Ordering is simple here, but core/library objects must remain available for dependent drivers.

## Test/Build Signals
Build signals are successful kbuild expansion and compilation under the corresponding `CONFIG_SERIO_*` options. A local consistency check should compare this Makefile against `Kconfig` entries and source filenames.

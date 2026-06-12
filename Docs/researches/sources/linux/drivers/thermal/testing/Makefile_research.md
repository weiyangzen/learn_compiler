# Research: sources/linux/drivers/thermal/testing/Makefile

## Purpose
This Makefile builds the thermal core testing facility as a composite object when `CONFIG_THERMAL_CORE_TESTING` is enabled.

## Important APIs and Data Structures
The build target is `thermal-testing.o`. It is composed from `command.o` and `zone.o`.

## Control Flow
Kbuild includes `thermal-testing.o` through `obj-$(CONFIG_THERMAL_CORE_TESTING)`. The composite object links the debugfs command parser from `command.c` with the thermal-zone template implementation from `zone.c`.

## Dependencies
The file depends on the `CONFIG_THERMAL_CORE_TESTING` Kconfig symbol and on the two local source files sharing declarations through `thermal_testing.h`.

## Integration Points
This is the build glue for the debugfs testing facility under `debugfs/thermal-testing`. It must stay aligned with declarations in `thermal_testing.h` and module init/exit in `command.c`.

## Risks
Adding new testing commands or zone helpers without updating the composite object list would produce unresolved symbols or missing functionality. Because the module is a test facility, compile coverage may be the main signal in many configurations.

## Test and Build Signals
Expected build signal is creation of `thermal-testing.o` containing both `command.o` and `zone.o` when `CONFIG_THERMAL_CORE_TESTING` is set. Runtime signal is the presence of `debugfs/thermal-testing/command`.

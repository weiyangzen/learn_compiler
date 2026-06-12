# Research: sources/linux/drivers/thermal/testing/thermal_testing.h

## Purpose
This header defines the private interface between the thermal testing command parser and the zone-template implementation.

## Important APIs and Data Structures
The shared global is `d_testing`, the debugfs root. Function declarations cover zone-template lifecycle (`tt_add_tz()`, `tt_del_tz()`), trip-template creation (`tt_zone_add_trip()`), thermal-zone registration (`tt_zone_reg()`), unregistration (`tt_zone_unreg()`), and module cleanup (`tt_zone_cleanup()`).

## Control Flow
The header has no runtime control flow. `command.c` calls the declared functions after parsing debugfs commands, while `zone.c` defines them and uses `d_testing` for debugfs directory creation.

## Dependencies
The header depends on `struct dentry` being visible to including C files through their own debugfs includes. It is private to `drivers/thermal/testing`.

## Integration Points
This file is the coupling point that lets `thermal-testing.o` split command parsing and zone state management into separate source files while linking them into one module.

## Risks
Any new command added to `command.c` needs a matching declaration and implementation if it crosses file boundaries. Since the header has no include guard, repeated inclusion in one translation unit would be unsafe, although current use includes it once per C file.

## Test and Build Signals
The main signal is successful compilation of `command.c` and `zone.c` into the composite testing module without missing prototypes or unresolved symbols. Runtime behavior is validated through the command file under `debugfs/thermal-testing`.

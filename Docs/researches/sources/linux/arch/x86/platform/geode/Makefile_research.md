# Research: sources/linux/arch/x86/platform/geode/Makefile

## Purpose
This Makefile selects which AMD Geode platform support objects are built for x86 boards in this directory.

## Important APIs/Data Structures
- `obj-$(CONFIG_GEODE_COMMON) += geode-common.o` builds the shared helper layer.
- `obj-$(CONFIG_ALIX)`, `obj-$(CONFIG_NET5501)`, and `obj-$(CONFIG_GEOS)` gate per-board detection/registration code.

## Control Flow
- Kbuild includes this file during x86 platform object selection.
- Enabled Kconfig symbols cause the corresponding objects to be linked into the built-in kernel image.

## Dependencies
- Depends on Kconfig symbols defined elsewhere in the x86 platform configuration.
- Downstream objects depend on GPIO, input, LED, DMI, and Geode support code.

## Integration Points
- The file is the build-time join point between Kconfig and the Geode board source files in this directory.

## Risks
- Mis-set Kconfig options can omit required board support or pull in detection logic that never matches.
- There is no module split here; the code is intended as built-in platform support.

## Test/Build Signals
- Successful kernel build with the relevant `CONFIG_*` symbols is the main signal.
- Object names in this file show exactly which board files can appear in the linked image.

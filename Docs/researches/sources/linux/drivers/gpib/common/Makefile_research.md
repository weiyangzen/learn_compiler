# Research: sources/linux/drivers/gpib/common/Makefile

## Purpose
This Makefile defines the common GPIB support module build target. It turns the shared operating-system layer and GPIB library helpers into one kernel object when `CONFIG_GPIB_COMMON` is enabled.

## Important APIs/Data Structures
The central build artifact is `gpib_common.o`. Its object list is `gpib_os.o iblib.o`, so the module combines the character-device/ioctl layer with the bus operation helpers.

## Control Flow
Kbuild evaluates `obj-$(CONFIG_GPIB_COMMON) += gpib_common.o`. If the config symbol is enabled, it links `gpib_os.o` and `iblib.o` into the composite module named `gpib_common`.

## Dependencies
This file depends on Linux Kbuild composite-object semantics and the `CONFIG_GPIB_COMMON` configuration symbol. The source files it references are both in the listed common subset.

## Integration Points
Board-specific drivers in other GPIB subdirectories register their `gpib_interface` structures with symbols provided by this common module. Without this Makefile target, the shared registration, char-device, ioctl, timeout, status queue, and bus helper symbols are not available as a module.

## Risks
The Makefile is intentionally minimal. The main risk is configuration ordering: board drivers require the common object to be built or otherwise selected, but that dependency is not represented here beyond the `CONFIG_GPIB_COMMON` target itself.

## Test/Build Signals
Expected build output is a `gpib_common` module containing both `gpib_os` and `iblib` code. A kernel build with `CONFIG_GPIB_COMMON=m` or built-in should compile both source files and resolve exported common GPIB symbols for dependent drivers.

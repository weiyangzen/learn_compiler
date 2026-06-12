# Research: sources/linux/drivers/base/firmware_loader/Makefile

## Purpose
This `Makefile` assembles the firmware loader objects and conditionally links optional helper components based on kernel configuration.

## Important APIs/Data Structures
The key build targets are `fallback_table.o`, the composite `firmware_class.o`, and the always-entered `builtin/` subdirectory. `firmware_class-objs := main.o` defines the base object set, and conditional `firmware_class-*` lines append `fallback.o`, `fallback_platform.o`, `sysfs.o`, and `sysfs_upload.o`.

## Control Flow
When `CONFIG_FW_LOADER` is enabled, `firmware_class.o` is produced from `main.o` plus selected helper objects. `CONFIG_FW_LOADER_USER_HELPER` separately builds `fallback_table.o`, which provides the sysctl-backed fallback configuration table. Regardless of `FW_LOADER`, `obj-y += builtin/` enters the built-in firmware directory so its objects can contribute when `CONFIG_EXTRA_FIRMWARE` is set.

## Dependencies
This file depends entirely on Kconfig symbols from `Kconfig` in the same directory and on the subdirectory `builtin/Makefile` to generate built-in firmware objects.

## Integration Points
It is the build-time nexus for `main.c`, `fallback*.c`, `sysfs*.c`, and the built-in firmware support code. Any report on runtime behavior in those C files needs to be interpreted through this object selection logic.

## Risks
Because `fallback_table.o` is separate from `firmware_class.o`, sysfs fallback configuration lives outside the main loader object and only exists when the user-helper feature is enabled. Misreading this file could lead to assuming a helper source is linked when it is actually compiled out.

## Test/Build Signals
The build result itself is the primary signal: presence or absence of `firmware_class.o` members and `fallback_table.o`. Failed links around missing optional symbols usually point back to a configuration/object mismatch defined here.

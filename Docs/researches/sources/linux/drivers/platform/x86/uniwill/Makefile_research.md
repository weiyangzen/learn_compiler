# Research: sources/linux/drivers/platform/x86/uniwill/Makefile

## Purpose
Builds the Uniwill laptop platform driver as a single object from its ACPI/EC implementation and WMI event implementation.

## Important APIs/Data Structures
`obj-$(CONFIG_UNIWILL_LAPTOP) += uniwill-laptop.o` emits the driver conditionally, and `uniwill-laptop-y := uniwill-acpi.o uniwill-wmi.o` links the two source objects together.

## Control Flow
When `CONFIG_UNIWILL_LAPTOP` is enabled, kbuild compiles both implementation files and links them into `uniwill-laptop.o` or `uniwill-laptop.ko`.

## Dependencies
Depends on the Kconfig symbol for all compile-time gating. The source split requires `uniwill-acpi.c` to call registration functions implemented by `uniwill-wmi.c`.

## Integration Points
Connects the platform/x86 Uniwill directory to kbuild and ensures WMI notifier support is linked with the ACPI platform driver.

## Risks
Dropping either object would create missing symbols or lose event delivery. Keeping both files in one module means their init/exit ordering must remain coordinated in source.

## Test/Build Signals
A module build should produce `uniwill-laptop.ko`; built-in builds should link both object files without unresolved references to `uniwill_wmi_register_driver()` or notifier helpers.

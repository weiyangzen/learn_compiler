# Research: sources/linux/drivers/platform/x86/x86-android-tablets/Kconfig

## Purpose
Declares the x86 Android tablet DSDT fixups driver option for tablets whose factory Android kernels hardcoded devices, GPIOs, and addresses not represented correctly in ACPI.

## Important APIs/Data Structures
Defines `CONFIG_X86_ANDROID_TABLETS` as a tristate. It depends on I2C, SPI, serial device bus, GPIO library, PMIC opregion, ACPI, EFI, and PCI. It selects LED and power supply support.

## Control Flow
When enabled, the driver can be built in or as a module and its board tables instantiate missing I2C/SPI/serdev/platform devices based on DMI matches.

## Dependencies
Dependencies reflect the subsystems touched by `core.c` and board files: I2C, SPI, serdev, GPIO, ACPI, EFI, PCI, LEDs, and power supplies.

## Integration Points
Feeds the x86 Android tablets Makefile, which builds the core, DMI table, shared power-supply info, and board-specific files.

## Risks
This driver is intentionally broad for generic distro kernels; DMI matching must prevent fixups from running on unrelated machines. Missing selected support can break board-specific devices.

## Test/Build Signals
Kconfig should permit module builds for generic x86 configurations. Enabling the symbol should compile the board tables and the optional Vexia EC helper object.

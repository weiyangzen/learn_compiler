# Research: sources/linux/drivers/platform/x86/Kconfig

## Purpose
This Kconfig file defines the x86 platform-specific driver menu, including vendor laptop extras, WMI clients, rfkill/input helpers, backlight, platform profile, hwmon, and board-specific platform drivers.

## Important APIs/data structures
The top-level symbol is `X86_PLATFORM_DEVICES`, a bool menu depending on `X86`. The file defines many tristate/bool driver symbols, including the listed subset's `ACER_WIRELESS` and `ACER_WMI`. It also sources vendor submenus such as `uniwill`, `amd`, `dell`, `hp`, `intel`, `lenovo`, `x86-android-tablets`, `siemens`, and `tuxedo`.

## Control flow
If `X86_PLATFORM_DEVICES` is enabled, individual driver options become available. Each option declares dependencies and selected helper subsystems. `ACER_WIRELESS` depends on ACPI and INPUT. `ACER_WMI` depends on backlight, i8042, input, optional rfkill/video constraints, ACPI EC, ACPI WMI, and hwmon, and selects sparse keymap, LEDs, and ACPI platform profile support.

## Dependencies
Dependencies span ACPI, ACPI_WMI, ACPI_EC, DMI, input, sparse keymap, rfkill, backlight, hwmon, LEDs, I2C/SPI/GPIO/PCI, platform profile, and architecture-specific X86 features.

## Integration points
The symbols defined here are consumed by `drivers/platform/x86/Makefile`. They also constrain driver availability based on subsystem support, preventing platform drivers from building without their required core APIs.

## Risks
Because this menu aggregates many unrelated platform drivers, dependency mistakes can either hide valid drivers or allow invalid builds. Optional dependency expressions such as `RFKILL || RFKILL = n` and `ACPI_VIDEO || ACPI_VIDEO = n` are important for module/built-in compatibility.

## Test/build signals
Build signals are Kconfig resolution for selected platform drivers and successful kbuild object inclusion from the Makefile. For this work item, relevant symbols are `CONFIG_ACER_WIRELESS` and `CONFIG_ACER_WMI`.

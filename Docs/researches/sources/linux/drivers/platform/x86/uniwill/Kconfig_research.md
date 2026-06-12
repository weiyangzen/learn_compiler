# Research: sources/linux/drivers/platform/x86/uniwill/Kconfig

## Purpose
Defines the Kconfig menu for Uniwill x86 platform drivers and the `UNIWILL_LAPTOP` extras driver option.

## Important APIs/Data Structures
Declares `menuconfig X86_PLATFORM_DRIVERS_UNIWILL` gated by `X86_PLATFORM_DEVICES`, and `config UNIWILL_LAPTOP` as a tristate defaulting to module. `UNIWILL_LAPTOP` depends on ACPI, ACPI WMI, ACPI battery, HWMON, INPUT, multicolor LED class, and DMI, and selects REGMAP plus INPUT_SPARSEKMAP.

## Control Flow
The top-level menu controls visibility. If enabled, the laptop extras option can be built in or as a module and pulls in its selected helper frameworks.

## Dependencies
The dependency list mirrors the features in `uniwill-acpi.c`: EC access through ACPI, WMI hotkey events, battery extension hooks, hwmon, input sparse keymap, LED multicolor, DMI matching, and regmap.

## Integration Points
Feeds the Uniwill Makefile conditional that builds `uniwill-laptop.o` from ACPI and WMI source files.

## Risks
The option defaults to module, so generic kernels may build it broadly; runtime DMI gating in the driver is therefore important. Missing dependencies would remove user-visible features or break compilation.

## Test/Build Signals
Kconfig should expose the Uniwill submenu and `UNIWILL_LAPTOP`. Enabling it should also select REGMAP and INPUT_SPARSEKMAP and build the combined object.

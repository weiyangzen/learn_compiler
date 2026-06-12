# Research: sources/linux/drivers/acpi/pmic/Makefile

## Purpose
Maps ACPI PMIC Kconfig symbols to the actual object files that implement the opregion framework and each PMIC-specific handler.

## Important APIs/Data Structures
This is purely build metadata. The central relationships are `CONFIG_PMIC_OPREGION -> intel_pmic.o` and each per-platform config symbol to its corresponding source object, including `tps68470_pmic.o`.

## Control Flow
At build time, Kbuild evaluates each `obj-$(CONFIG_...)` assignment. If a symbol is `y`, the corresponding object is linked into the built-in kernel image for the ACPI PMIC subtree.

## Dependencies
Depends indirectly on `pmic/Kconfig`, because these object selections are only meaningful when the config symbols are defined and satisfiable. It also assumes the source files export any required shared symbols, especially `intel_pmic_install_opregion_handler()` from `intel_pmic.o`.

## Integration Points
This file is the glue between configuration and compiled code. The shared Intel PMIC core is built once under `CONFIG_PMIC_OPREGION`, and all Intel-family variant drivers depend on it at link time.

## Risks
If the shared core were omitted while a variant object were selected, link failures would result. The current structure avoids that by gating the variant options behind the Kconfig submenu.

## Test/Build Signals
The signal is the final built object list for `drivers/acpi/pmic/`. Presence or absence of builtin platform drivers at boot should match the selected config symbols.

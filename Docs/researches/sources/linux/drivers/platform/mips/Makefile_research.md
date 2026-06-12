# Research: sources/linux/drivers/platform/mips/Makefile

## Purpose
`Makefile` maps MIPS platform driver Kconfig symbols to object files. It is the build-system companion to `sources/linux/drivers/platform/mips/Kconfig`.

## Important APIs and Data Structures
- `obj-$(CONFIG_CPU_HWMON) += cpu_hwmon.o` builds the Loongson CPU hwmon driver.
- `obj-$(CONFIG_RS780E_ACPI) += rs780e-acpi.o` builds the RS780E ACPI controller driver.
- `obj-$(CONFIG_LS2K_RESET) += ls2k-reset.o` builds the Loongson-2K reset controller driver.

## Control Flow
- During kbuild evaluation, each `obj-$()` assignment expands to `obj-y`, `obj-m`, or nothing depending on the matching Kconfig symbol.
- Built-in or modular behavior follows the symbol type and configuration selected by Kconfig.

## Dependencies
- Depends on symbols declared in the same directory's `Kconfig`.
- Depends on the corresponding source files existing in `sources/linux/drivers/platform/mips/`.
- Included by the broader kernel drivers/platform build when the MIPS platform directory is reached.

## Integration Points
- Connects configuration options to compiled kernel objects.
- Complements the MIPS platform menu by ensuring each enabled option has a build artifact.

## Risks
- Symbol or object-name drift between Kconfig and Makefile would silently omit a driver from builds.
- Since all entries are direct object mappings, any new source file requires both Kconfig and Makefile updates.

## Test and Build Signals
- Build tests should toggle `CONFIG_CPU_HWMON`, `CONFIG_RS780E_ACPI`, and `CONFIG_LS2K_RESET` and confirm the expected objects are compiled.
- Static validation can compare Makefile symbols against Kconfig declarations.

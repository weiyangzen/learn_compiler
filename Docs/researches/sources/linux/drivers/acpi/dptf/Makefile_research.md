# Research: sources/linux/drivers/acpi/dptf/Makefile

## Purpose
Maps the DPTF Kconfig options in this directory to the object files that implement them.

## Important APIs/Data Structures
- `obj-$(CONFIG_DPTF_POWER) += dptf_power.o`
- `obj-$(CONFIG_DPTF_PCH_FIVR) += dptf_pch_fivr.o`

## Control Flow
This is pure Kbuild wiring. If the corresponding `CONFIG_*` symbol is enabled, Kbuild adds the object to the build, either built-in or modular depending on the symbol’s tristate value.

## Dependencies
- Kbuild.
- `Kconfig` symbols defined in `sources/linux/drivers/acpi/dptf/Kconfig`.
- Source files `dptf_power.c` and `dptf_pch_fivr.c`.

## Integration Points
- Converts DPTF config choices into actual compilation of the two participant drivers.
- Establishes the one-to-one build link between this subset’s runtime sources and their config symbols.

## Risks
- Very low local complexity; the main risk is symbol/object drift if Kconfig names or filenames change without updating this Makefile.

## Test/Build Signals
- `make` should include `dptf_power.o` and/or `dptf_pch_fivr.o` only when their config symbols are enabled.
- Missing object build output despite enabled configs would point here or at symbol-definition drift.

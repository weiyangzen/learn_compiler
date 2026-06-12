# Research: sources/linux/drivers/acpi/dptf/Kconfig

## Purpose
Defines the Kconfig surface for ACPI DPTF support in this directory, introducing the top-level `ACPI_DPTF` menu and the two participant-driver options built from the listed source subset.

## Important APIs/Data Structures
- `menuconfig ACPI_DPTF`: top-level boolean gate for Intel Dynamic Platform and Thermal Framework support on `X86`.
- `config DPTF_POWER`: tristate option for the platform power participant driver module `dptf_power`.
- `config DPTF_PCH_FIVR`: tristate option for the PCH FIVR participant driver module `dptf_pch_fivr`.

## Control Flow
The file does not execute runtime code; its control flow is build-time selection. Enabling `ACPI_DPTF` reveals the submenu. Within it, selecting `DPTF_POWER` and/or `DPTF_PCH_FIVR` causes Kbuild to compile the corresponding drivers, typically as modules because both default to `m`.

## Dependencies
- Kconfig language and the ACPI/x86 build environment.
- Matching Kbuild rules in `sources/linux/drivers/acpi/dptf/Makefile`.
- Runtime driver code in `dptf_power.c` and `dptf_pch_fivr.c`.

## Integration Points
- Acts as the build-time entry point for the DPTF participant drivers in this subset.
- The help text documents the ACPI participant classes and the user-visible module names.

## Risks
- The top-level dependency is only `X86`, so integration assumes the wider kernel configuration provides the ACPI and platform infrastructure those drivers need.
- Because both subordinate options default to modules, a configuration that enables `ACPI_DPTF` but strips modules will need explicit built-in selection to retain functionality.

## Test/Build Signals
- `make menuconfig` should show the DPTF menu on x86.
- Successful selection should result in `CONFIG_DPTF_POWER` and/or `CONFIG_DPTF_PCH_FIVR` and corresponding objects being built by the local Makefile.
- The help text names the expected module outputs: `dptf_power` and `dptf_pch_fivr`.

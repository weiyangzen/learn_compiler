# Research: sources/linux/drivers/thermal/intel/int340x_thermal/Kconfig

## Purpose
This file configures Intel ACPI INT340x thermal drivers. It enables the INT3400 master and related slave drivers, ACPI thermal relationship support, display thermal support, and optional MMIO RAPL support.

## Important APIs/Data Structures
Key symbols are `INT340X_THERMAL`, `ACPI_THERMAL_REL`, `INT3406_THERMAL`, and `PROC_THERMAL_MMIO_RAPL`. `INT340X_THERMAL` selects shared dependencies including thermal netlink, ACPI fan/lib, Intel SoC DTS IOSF core, Intel TCC, ACPI platform profile, and optionally processor thermal RAPL.

## Control Flow
When `INT340X_THERMAL` is enabled, the nested `if INT340X_THERMAL` exposes `INT3406_THERMAL` and `PROC_THERMAL_MMIO_RAPL`. `ACPI_THERMAL_REL` is a hidden tristate selected by INT340x and constrained to ACPI.

## Dependencies
The main driver depends on `X86_64`, `ACPI`, `PCI`, and `NET`. Display thermal additionally depends on `ACPI_VIDEO`; RAPL support selects `INTEL_RAPL_CORE`.

## Integration Points
The symbols feed `sources/linux/drivers/thermal/intel/int340x_thermal/Makefile` and govern ACPI device drivers such as `int3400_thermal.c`, `int3401_thermal.c`, and `acpi_thermal_rel.c`.

## Risks
The broad `INT340X_THERMAL` symbol builds many objects, so dependency omissions affect multiple drivers. Hidden `ACPI_THERMAL_REL` must stay selected for INT3400 relationship-table export.

## Test/Build Signals
Signals include INT340x prompts under matching x86_64 ACPI PCI NET configs, selected helper symbols in `.config`, and successful build of the broad INT340x object set.

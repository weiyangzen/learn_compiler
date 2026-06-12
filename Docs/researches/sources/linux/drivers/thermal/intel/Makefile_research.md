# Research: sources/linux/drivers/thermal/intel/Makefile

## Purpose
This Makefile maps Intel thermal Kconfig symbols to driver objects and descends into the INT340x ACPI thermal subdirectory.

## Important APIs/Data Structures
The build mappings include objects for TCC, powerclamp, package thermal, SoC DTS IOSF, SoC DTS thermal, Quark DTS, Broxton PMIC thermal, PCH thermal, TCC cooling, thermal throttle vector, HFI thermal, and the `int340x_thermal/` subdirectory.

## Control Flow
Kbuild adds each object when its `CONFIG_*` symbol is enabled. `obj-$(CONFIG_INT340X_THERMAL) += int340x_thermal/` triggers recursive processing of the INT340x Makefile.

## Dependencies
Kconfig provides dependency validation. This file depends on object names matching source files and on the subdirectory Makefile existing.

## Integration Points
It is included by the parent thermal Makefile and contributes Intel thermal drivers to either built-in or module builds.

## Risks
Symbol/object mismatches cause missing drivers or build failures. The subdirectory is only entered with `INT340X_THERMAL`, so objects selected by `ACPI_THERMAL_REL` alone rely on that symbol path in this tree.

## Test/Build Signals
Build signals are expected `.o` generation for enabled configs, recursive entry into `int340x_thermal/`, and successful linking for module and built-in combinations.

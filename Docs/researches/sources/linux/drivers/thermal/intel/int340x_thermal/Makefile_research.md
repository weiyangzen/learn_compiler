# Research: sources/linux/drivers/thermal/intel/int340x_thermal/Makefile

## Purpose
This Makefile lists the object files built for Intel ACPI INT340x thermal support.

## Important APIs/Data Structures
Most objects are gated by `CONFIG_INT340X_THERMAL`, including `int3400_thermal.o`, `int340x_thermal_zone.o`, `int3402_thermal.o`, `int3403_thermal.o`, processor thermal device files, RFIM, platform temperature control, mailbox, workload hints, power floor, and SoC slider support. `int3406_thermal.o`, `acpi_thermal_rel.o`, and `processor_thermal_rapl.o` have separate symbols.

## Control Flow
Kbuild adds the listed objects according to configuration. The broad INT340x symbol builds a suite of cooperating ACPI/platform drivers rather than one composite object.

## Dependencies
Dependencies are enforced by the INT340x Kconfig file and the parent Intel Kconfig. This file depends on all listed source files being present in the subdirectory.

## Integration Points
The parent Intel Makefile enters this directory when `CONFIG_INT340X_THERMAL` is enabled. The relationship-table object is built by `CONFIG_ACPI_THERMAL_REL`.

## Risks
Because many objects share the same symbol, compile errors in any one INT340x file break the whole feature. Separate RAPL and display symbols must remain synchronized with Kconfig dependencies.

## Test/Build Signals
Build signals include all expected INT340x objects in the build log for `CONFIG_INT340X_THERMAL=y/m`, plus conditional inclusion of `int3406_thermal.o`, `acpi_thermal_rel.o`, and `processor_thermal_rapl.o`.

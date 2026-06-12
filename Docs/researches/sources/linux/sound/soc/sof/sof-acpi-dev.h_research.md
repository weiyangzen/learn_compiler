# Research: sources/linux/sound/soc/sof/sof-acpi-dev.h

## Purpose
Declares the SOF ACPI glue interface for platform-specific ACPI drivers.

## Important APIs/Data Structures
Declares external `sof_acpi_pm`, `sof_acpi_probe()`, and `sof_acpi_remove()`.

## Control Flow
No executable flow; the header exposes ACPI probe/remove and PM symbols.

## Dependencies
Relies on users including platform-device and SOF descriptor type definitions.

## Integration Points
Included by ACPI SOF platform drivers that delegate generic probe/remove behavior to `sof-acpi-dev.c`.

## Risks
The exported namespace in the C file means module users must import the matching namespace. Prototype drift would break ACPI platform builds.

## Test/Build Signals
Compile validates ACPI driver users. Runtime signals come from ACPI probe and PM callbacks.

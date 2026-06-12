# Research: sources/linux/include/acpi/reboot.h

## Purpose
Declares the ACPI reboot hook used by Linux reboot paths when ACPI support is available.

## Important APIs/Data Structures
The only API is `acpi_reboot()`, exposed as an external function with `CONFIG_ACPI` and as an empty inline stub otherwise.

## Control Flow
Compile-time selection chooses the real ACPI reboot path or a no-op. Runtime reboot sequencing is implemented elsewhere.

## Dependencies
Depends only on `CONFIG_ACPI` from the build configuration.

## Integration Points
Used by architecture or generic reboot code to invoke ACPI reset mechanisms when firmware exposes them.

## Risks
Callers must not assume ACPI reboot does anything when ACPI is disabled. The real implementation may interact with firmware reset registers, so ordering with other reboot mechanisms matters outside this header.

## Test/Build Signals
Builds with and without `CONFIG_ACPI` validate both declarations. Runtime signal is successful reboot through ACPI reset on systems that require it.

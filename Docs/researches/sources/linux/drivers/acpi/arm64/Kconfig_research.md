# Research: sources/linux/drivers/acpi/arm64/Kconfig

## Purpose
This Kconfig file defines the arm64 ACPI feature switches for the local driver set, including IORT, GTDT, AGDI, APMT, and MPAM support.

## Important APIs/data structures
- The substantive interface here is configuration symbols rather than runtime APIs: `CONFIG_ACPI_IORT`, `CONFIG_ACPI_GTDT`, `CONFIG_ACPI_AGDI`, `CONFIG_ACPI_APMT`, and `CONFIG_ACPI_MPAM`.
- `CONFIG_ACPI_AGDI` is the only user-visible prompt in this file and depends on `ARM_SDE_INTERFACE`.

## Control flow
- There is no runtime control flow; the file drives compile-time inclusion and option visibility.
- `CONFIG_ACPI_AGDI` help text documents the expected platform behavior: parse AGDI and listen for a diagnostic dump/reset command.

## Dependencies
- Depends on the kernel Kconfig system and, for AGDI, the SDEI configuration dependency.

## Integration points
- Feeds directly into `drivers/acpi/arm64/Makefile`, which selects the corresponding object files.
- The symbol set is consumed by `init.c` via `IS_ENABLED()` checks for early arch ACPI initialization.

## Risks
- As written, most symbols are bools without user prompts, so their enablement is controlled elsewhere; incorrect defaults or unmet dependencies would silently remove functionality.
- AGDI specifically will not build unless SDEI support is present.

## Test/build signals
- The build signal is whether the related objects appear in the arm64 ACPI object list.
- Misconfiguration would show up as missing driver code paths rather than runtime errors in this file itself.

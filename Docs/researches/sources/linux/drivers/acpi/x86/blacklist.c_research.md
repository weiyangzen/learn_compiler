# Research: sources/linux/drivers/acpi/x86/blacklist.c

## Purpose
This file implements early x86 ACPI platform rejection and quirk activation. It checks firmware signatures against a hardcoded blacklist of known-bad BIOS revisions and optionally enables the ACPI `_REV` override on specific DMI-matched systems.

## Important APIs/Data Structures
- `static struct acpi_platform_list acpi_blacklist[]` contains OEM ID, table ID, revision comparison operator, reason text, and a severity bit.
- `int __init acpi_blacklisted(void)` is the main entry point.
- `acpi_rev_dmi_table[]` holds DMI callbacks that may invoke `acpi_rev_override_setup(NULL)` when `CONFIG_ACPI_REV_OVERRIDE_POSSIBLE` is enabled.

## Control Flow
`acpi_blacklisted()` calls `acpi_match_platform_list(acpi_blacklist)`. On a match it logs the firmware identifiers, explains the reason, and returns the stored severity bit as the blacklist result. It always also calls `early_acpi_osi_init()`, then runs `dmi_check_system(acpi_rev_dmi_table)` when DMI support is present.

The `_REV` override path is separate from hard blacklisting: selected Dell systems trigger `dmi_enable_rev_override()`, which logs the quirk and forces ACPI `_REV` to 5.

## Dependencies
- ACPI platform list matching and OSI initialization.
- DMI for machine-specific `_REV` overrides.
- Compile-time gating by `CONFIG_DMI` and `CONFIG_ACPI_REV_OVERRIDE_POSSIBLE`.

## Integration Points
- This file feeds early ACPI bring-up policy, deciding whether known-bad firmware should be treated as recoverable or fatal.
- The `_REV` override affects AML behavior on matched platforms and is meant to correct firmware paths that depend on Windows-like ACPI revision reporting.

## Risks
- The blacklist is static and only as good as its signature granularity; overly broad matches can disable ACPI on hardware that might otherwise work.
- `_REV` override changes AML execution behavior globally on matched systems, so it is high-impact even though it is targeted through DMI.

## Test/Build Signals
- Boot logs are the primary validation surface: matched blacklist entries and DMI `_REV` override activations are explicitly logged.
- Coverage requires DMI-enabled x86 ACPI builds and real or emulated firmware signatures that hit both fatal and recoverable paths.

# Research: sources/linux/drivers/acpi/osi.c

## Purpose
`osi.c` implements the kernel policy for ACPI `_OSI` responses. It decides which interface strings Linux reports as supported, how boot parameters modify that set, and which DMI quirks override the default policy for specific machines.

## Important APIs/Data Structures
The core state is `osi_config`, which tracks default disabling policy plus explicit Linux/Darwin enablement and whether that enablement came from DMI or command line.

`osi_setup_entries` is the bounded mutable table of interface strings to add or delete.

Important entry points are:
- `acpi_osi_setup()`
- `early_acpi_osi_init()`
- `acpi_osi_init()`
- `acpi_osi_is_win8()`

Internal helpers include `acpi_osi_handler()`, `acpi_osi_setup_late()`, the Linux/Darwin enablement helpers, and the DMI callback table.

## Control Flow
Early boot parameters are parsed through `__setup("acpi_osi=", osi_setup)`, which normalizes special cases like `Linux`, `!Linux`, `Darwin`, and `!Darwin` into targeted policy updates.

`acpi_osi_setup()` updates the pending table or global disabling mode. It supports:
- empty string to disable `_OSI` entirely
- `!` forms to disable individual or all strings
- raw strings to add support

Before ACPICA starts using the finalized set, `early_acpi_osi_init()` runs DMI-based policy overrides. Those quirks mostly disable specific Windows version strings or selectively re-enable `_OSI("Linux")`; Apple hardware also enables `_OSI("Darwin")`.

Later, `acpi_osi_init()` installs `acpi_osi_handler()` and commits the accumulated policy through `acpi_osi_setup_late()`, which calls `acpi_install_interface()`, `acpi_remove_interface()`, or `acpi_update_interfaces()` as needed.

`acpi_osi_handler()` is observational: it logs once when firmware queries `"Linux"` or `"Darwin"` and indicates whether Linux honored or ignored that query.

## Dependencies
The file depends on ACPICA interface-management APIs, DMI matching, x86 Apple platform detection, and kernel early boot parameter handling.

## Integration Points
This is the policy layer between firmware `_OSI(...)` calls and ACPICA’s interface database. ACPI AML behavior can change significantly depending on these reported OS strings, so `osi.c` indirectly affects many device drivers and platform methods.

It is initialized from `acpi_os_initialize1()` in `osl.c`.

## Risks
`_OSI` policy is inherently firmware-quirk-sensitive. Returning the wrong answer for a given machine can route AML down broken code paths, disable features, or trigger vendor-specific bugs.

The bounded `OSI_STRING_ENTRIES_MAX` table means there is a hard cap on queued interface edits from command-line parsing.

Because DMI and command-line policy can both touch Linux/Darwin behavior, the code has to carefully track provenance to log meaningful decisions and avoid unintentional overrides.

## Test/Build Signals
The file emits strong boot-time logs when it adds/removes `_OSI` strings or when firmware queries Linux/Darwin.

Functional validation is platform-specific: correct brightness, hotkeys, sleep behavior, and device enumeration on quirked systems are the practical signals that the chosen `_OSI` policy is correct.

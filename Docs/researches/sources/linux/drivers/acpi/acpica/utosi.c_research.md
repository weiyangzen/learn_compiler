# Research: sources/linux/drivers/acpi/acpica/utosi.c

## Purpose
This file implements ACPICA's internal `_OSI` support policy and runtime interface list management. It determines which OS/vendor and feature-group strings firmware sees as supported and tracks the newest Windows compatibility level requested by AML.

## Important APIs/Data Structures
The central data structure is `struct acpi_interface_info`, populated initially by the static `acpi_default_supported_interfaces[]` table. Main APIs are `acpi_ut_initialize_interfaces()`, `acpi_ut_interface_terminate()`, `acpi_ut_install_interface()`, `acpi_ut_remove_interface()`, `acpi_ut_update_interfaces()`, `acpi_ut_get_interface()`, and `acpi_ut_osi_implementation()`.

## Control Flow
Initialization acquires the global `_OSI` mutex, points `acpi_gbl_supported_interfaces` at the static table, and links the array into a list. Runtime interface installation/removal/update routines mutate that list under the same mutex, either toggling validity bits on static entries or allocating/freeing dynamic entries. `_OSI` execution validates its string argument, looks up the requested interface, updates `acpi_gbl_osi_data` when a newer Windows string is seen, optionally lets a host-installed interface handler override the result, and returns `ACPI_UINT64_MAX` for supported strings.

## Dependencies
The file depends on ACPICA global `_OSI` state, mutex support from `utmutex`, object creation for the return value, and optional host callbacks via `acpi_gbl_interface_handler`. Its policy table also depends on version constants such as `ACPI_OSI_WIN_*`.

## Integration Points
This is the core of firmware-visible `_OSI` behavior, so AML execution reaches this file whenever `_OSI` is evaluated. The external API layer in `utxface` wraps these internals for drivers or platform code that need to add/remove interface strings or install a custom interface handler.

## Risks
Firmware often branches heavily on `_OSI`, so changing the default table or validity semantics can alter AML execution paths system-wide. The distinction between static entries, default-invalid optional features, and dynamically allocated entries must remain correct to avoid leaking list nodes or exposing the wrong compatibility response to BIOS code.

## Test/Build Signals
Good signals include successful list initialization/termination, correct handling of duplicate add/remove requests, proper invalid-bit toggling for static entries, and correct `_OSI` return values for supported, unsupported, and overridden strings. Concurrent callers should also exercise mutex coverage around the shared interface list.

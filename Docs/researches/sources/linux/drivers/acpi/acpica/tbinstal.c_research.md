# Research: sources/linux/drivers/acpi/acpica/tbinstal.c

## Purpose
`tbinstal.c` owns installation, override, and uninstallation of ACPI table descriptors in the global root table list. It is the point where temporary validated descriptors become durable root-table entries and where host overrides are applied.

## Important APIs/data structures
- `acpi_tb_install_standard_table()` is the main ingestion path for physical or virtual tables.
- `acpi_tb_install_table_with_override()` allocates the next root-list slot, optionally applies OSL override hooks, initializes the final descriptor, prints the header, and updates DSDT integer width if needed.
- `acpi_tb_override_table()` performs logical override through `acpi_os_table_override()` first, then physical override through `acpi_os_physical_table_override()`.
- `acpi_tb_uninstall_table()` invalidates and frees a descriptor's backing table when appropriate.
- Central structure: `struct acpi_table_desc`, especially its `address`, `flags`, `pointer`, and validation state.

## Control flow
The standard install path is:
1. Build a temporary descriptor with `acpi_tb_acquire_temp_table()`.
2. Optionally ignore SSDTs if global debug policy disables them.
3. Lock `ACPI_MTX_TABLES`.
4. Validate/deduplicate with `acpi_tb_verify_temp_table()`.
5. On success, install into the root list via `acpi_tb_install_table_with_override()`.
6. Drop the table lock, emit `ACPI_TABLE_EVENT_INSTALL` through `acpi_tb_notify_table()`, reacquire/release the lock, then release the temporary descriptor wrapper.

The override path validates the replacement table before replacing the original descriptor. It explicitly skips nested duplication checks for override tables, then reinitializes the original descriptor in place and marks it validated with `acpi_tb_validate_temp_table()`.

## Dependencies
- Table-manager helpers from `actables.h`: temporary descriptor acquisition/release, validation, invalidation, notification, and root-list slot allocation.
- OSL hooks `acpi_os_table_override()` and `acpi_os_physical_table_override()`.
- Mutex services around `ACPI_MTX_TABLES`.
- Utility support like `acpi_ut_set_integer_width()` and `acpi_tb_print_table_header()`.

## Integration points
This file connects firmware/root-table discovery, dynamic `Load`/`LoadTable` operations, and host-specific override policies. Any path that adds a table to ACPICA eventually depends on this logic to ensure consistent descriptor state and event notification.

## Risks
- The file intentionally returns `AE_OK` for the special `AE_CTRL_TERMINATE` case that represents a previously unloaded table becoming reloadable again; consumers must understand that the success code hides nontrivial internal state changes.
- Override handling trusts OSL-provided replacement tables after ACPICA validation; semantic mismatches beyond structural validity are not screened here.
- Table handler notification occurs outside the table mutex, which avoids lock inversion but exposes observers to concurrent state changes if they assume stronger serialization.

## Test/build signals
There are no in-file tests. The strongest runtime signals are table-header prints, install notifications, and diagnostics around failed temp-table acquisition or overrides. Build-time behavior is shaped by table-origin flags such as `ACPI_TABLE_ORIGIN_EXTERNAL_VIRTUAL` and `ACPI_TABLE_ORIGIN_INTERNAL_PHYSICAL`.

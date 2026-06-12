# Research: sources/linux/drivers/acpi/acpica/tbxfroot.c

## Purpose
`tbxfroot.c` finds and validates the RSDP in physical memory. It is the lowest-level ACPI table discovery code in this subset and is written to be usable even before the rest of ACPICA is fully initialized.

## Important APIs/data structures
- `acpi_tb_get_rsdp_length()` returns the effective RSDP length, using the legacy checksum size for revision < 2 and the table's `length` field otherwise.
- `acpi_tb_validate_rsdp()` checks signature and standard/extended checksums.
- `acpi_find_root_pointer()` scans the EBDA and upper BIOS region for a valid RSDP and returns its physical address.
- `acpi_tb_scan_memory_for_rsdp()` performs the 16-byte-aligned scan across a mapped memory window.
- Main structure: `struct acpi_table_rsdp`.

## Control flow
`acpi_find_root_pointer()` first maps the EBDA pointer location, converts the segment pointer into a physical address, and sanity-checks that address. If it looks plausible, the code maps a bounded EBDA window and scans it with `acpi_tb_scan_memory_for_rsdp()`. Failing that, it maps the high-memory search window from `ACPI_HI_RSDP_WINDOW_BASE` through `ACPI_HI_RSDP_WINDOW_SIZE` and scans again.

`acpi_tb_scan_memory_for_rsdp()` advances in `ACPI_RSDP_SCAN_STEP` increments, treating each candidate as an RSDP and calling `acpi_tb_validate_rsdp()`. The validation routine checks the signature first, then the legacy checksum, then the extended checksum for revision >= 2. The first fully valid candidate is returned.

## Dependencies
- OSL memory mapping functions `acpi_os_map_memory()` and `acpi_os_unmap_memory()`.
- Checksum support from `acpi_ut_checksum()`.
- Constants from `actables.h` such as `ACPI_EBDA_PTR_LOCATION`, `ACPI_HI_RSDP_WINDOW_BASE`, and checksum lengths.

## Integration points
This file feeds the table-manager startup path in `acpi_initialize_tables()`. Its output is the physical address later passed into root-table parsing. Because it does not depend on broader ACPICA state, it serves as the bootstrap boundary between platform firmware memory and ACPICA logic.

## Risks
- The search logic is x86 BIOS-memory specific: EBDA plus `E0000h-FFFFFh`. Portability relies on the surrounding OS layer deciding whether this path is appropriate.
- If mapping fails in either search region, the function returns `AE_NO_MEMORY`, which conflates true allocation failure with inability to access required physical memory.
- Multiple RSDP copies can exist; the code relies on checksum validation to distinguish the real one.

## Test/build signals
No unit tests are present. Strong runtime signals are `AE_BAD_SIGNATURE`, `AE_BAD_CHECKSUM`, `AE_NOT_FOUND`, and explicit `ACPI_BIOS_ERROR` logs when no valid RSDP is found. `ACPI_EXPORT_SYMBOL_INIT(acpi_find_root_pointer)` marks this as an initialization-stage external interface.

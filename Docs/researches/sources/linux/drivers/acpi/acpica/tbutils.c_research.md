# Research: sources/linux/drivers/acpi/acpica/tbutils.c

## Purpose
`tbutils.c` provides shared table-manager utilities around root-table parsing, DSDT/FACS handling, and descriptor reference management. It is the transition layer from the RSDP/RSDT/XSDT world into ACPICA's internal root-table array.

## Important APIs/data structures
- `acpi_tb_parse_root_table()` parses the RSDP-selected RSDT/XSDT, validates it, and installs each referenced table into `acpi_gbl_root_table_list`.
- `acpi_tb_initialize_facs()` selects `acpi_gbl_FACS` from either `facs` or `Xfacs` according to policy.
- `acpi_tb_check_dsdt_header()` compares the current DSDT header against `acpi_gbl_original_dsdt_header` to detect corruption or replacement.
- `acpi_tb_copy_dsdt()` clones the DSDT into heap memory and repoints the root-table descriptor to the copy.
- `acpi_tb_get_table()` / `acpi_tb_put_table()` implement descriptor-level validation-count reference tracking.
- Helper `acpi_tb_get_root_table_entry()` abstracts 32-bit RSDT versus 64-bit XSDT entry decoding.

## Control flow
`acpi_tb_parse_root_table()` maps the RSDP, chooses XSDT unless policy forbids it, maps the selected root table header to fetch full length, remaps the full table, verifies checksum, computes entry count, then iterates through entries. Each nonzero entry is installed with `acpi_tb_install_standard_table()`. When a just-installed entry is the FADT, the code records `acpi_gbl_fadt_index` and immediately calls `acpi_tb_parse_fadt()` so DSDT/FACS installation follows root-table discovery.

Reference management is separate: `acpi_tb_get_table()` validates/maps on first use and increments `validation_count` with overflow warnings; `acpi_tb_put_table()` decrements and invalidates/unmaps when the count reaches zero.

## Dependencies
- OSL mapping functions `acpi_os_map_memory()` and `acpi_os_unmap_memory()`.
- Checksum support through `acpi_ut_verify_checksum()`.
- Install path through `acpi_tb_install_standard_table()` and FADT parsing in `tbfadt.c`.
- Global table state in `acpi_gbl_root_table_list`, `acpi_gbl_fadt_index`, `acpi_gbl_DSDT`, `acpi_gbl_FACS`, and related policy flags.

## Integration points
This file is central to ACPICA startup:
- firmware discovery feeds into `acpi_tb_parse_root_table()`;
- FADT parsing and namespace loading depend on the indexes and pointers established here;
- late table consumers use `acpi_tb_get_table()` and `acpi_tb_put_table()` for safe descriptor lifetime management.

## Risks
- Root-table parsing continues table-by-table, so malformed secondary entries may be skipped while others load, producing partially degraded firmware views.
- `acpi_tb_copy_dsdt()` intentionally replaces the original mapping with an internal virtual copy; callers must respect the updated descriptor semantics.
- Validation-count overflow/underflow is only warned about, not hard-failed, which is useful for uptime but can mask misuse by callers.
- On 32-bit builds, `acpi_tb_get_root_table_entry()` can truncate XSDT addresses after logging a BIOS warning.

## Test/build signals
The file exposes strong diagnostic points: invalid root-table length, checksum failures, DSDT corruption messages, and validation-count warnings. Compile-time behavior depends on `ACPI_MACHINE_WIDTH`, `ACPI_RSDT_ENTRY_SIZE`, and `ACPI_XSDT_ENTRY_SIZE`. There are no unit tests embedded in the source.

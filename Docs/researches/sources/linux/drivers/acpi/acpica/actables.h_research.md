# Research: sources/linux/drivers/acpi/acpica/actables.h

## Purpose
`actables.h` exposes ACPICA's internal ACPI table-management interface. It covers root-table discovery, temporary and installed table descriptors, FADT parsing, namespace loading/unloading, owner-ID management, and table validation/override flows.

## Important APIs/Data Structures
- Root-discovery APIs: `acpi_allocate_root_table`, `acpi_tb_get_rsdp_length`, `acpi_tb_validate_rsdp`, and `acpi_tb_scan_memory_for_rsdp`.
- Descriptor-management APIs: `acpi_tb_get_next_table_descriptor`, `acpi_tb_init_table_descriptor`, `acpi_tb_acquire_temp_table`, `acpi_tb_release_temp_table`, `acpi_tb_validate_temp_table`, and `acpi_tb_verify_temp_table`.
- Installed-table lifecycle APIs: `acpi_tb_install_standard_table`, `acpi_tb_install_and_load_table`, `acpi_tb_load_table`, `acpi_tb_unload_table`, `acpi_tb_uninstall_table`, and `acpi_tb_terminate`.
- Table-status helpers: `acpi_tb_is_table_loaded`, `acpi_tb_set_table_loaded_flag`, `acpi_tb_validate_table`, `acpi_tb_invalidate_table`, `acpi_tb_acquire_table`, and `acpi_tb_release_table`.
- Namespace/ownership APIs: `acpi_tb_delete_namespace_by_owner`, `acpi_tb_allocate_owner_id`, `acpi_tb_release_owner_id`, and `acpi_tb_get_owner_id`.
- FADT/root-table utilities: `acpi_tb_parse_fadt`, `acpi_tb_create_local_fadt`, `acpi_tb_initialize_facs`, `acpi_tb_check_dsdt_header`, `acpi_tb_copy_dsdt`, and `acpi_tb_parse_root_table`.

## Control Flow
- ACPICA first locates and validates the RSDP, then parses the root table to enumerate concrete ACPI tables.
- Newly discovered tables can be staged as temporary descriptors, validated, optionally overridden, then promoted into the installed table list.
- Namespace load flow is explicit: install table, allocate owner ID, then `acpi_tb_load_table` / `acpi_tb_load_namespace`; unload flow reverses that via namespace deletion, uninstall, and owner-ID release.
- The API shape separates descriptor acquisition/release from validation/loading, which lets callers stage tables before committing them.

## Dependencies
- Relies on ACPICA table types such as `struct acpi_table_rsdp`, `struct acpi_table_desc`, `struct acpi_table_header`, and `struct acpi_namespace_node`.
- Uses ACPICA physical-address and owner-ID abstractions, so it sits at the boundary between OS mapping code and namespace/interpreter code.

## Integration Points
- Debugger table commands depend on these routines for listing, validating, and unloading tables.
- Namespace loader code consumes `acpi_tb_load_namespace`, `acpi_tb_load_table`, and owner-ID helpers.
- OS-specific table override and acquisition logic plugs into the temporary/install table flow exposed here.

## Risks
- Table-origin and override handling is subtle; incorrect flag propagation can lead to mapping leaks, double loads, or namespace ownership errors.
- Temporary-table validation and permanent install are separate phases, so skipped validation is a plausible integration bug.
- Table unload support is inherently risky because namespace nodes and owner IDs must stay synchronized.

## Test/Build Signals
- The header is dominated by lifecycle APIs, which is a signal that table load/unload and override scenarios are the relevant integration tests.
- `acpi_tb_check_dsdt_header`, `acpi_tb_validate_rsdp`, and `acpi_tb_validate_table` point to checksum/header validation as core correctness gates.
- Successful builds require consistency across table manager, namespace loader, and debugger consumers, since this header is purely declarative.

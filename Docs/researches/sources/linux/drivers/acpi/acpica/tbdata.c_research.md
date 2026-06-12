# Research: sources/linux/drivers/acpi/acpica/tbdata.c

## Purpose
`tbdata.c` manages ACPICA table descriptors and root-table-list lifecycle. It acquires and releases table mappings, validates temporary and installed tables, checks duplicates, resizes the global table array, manages owner IDs and loaded flags, and coordinates namespace load/unload notifications.

## Important APIs/Data Structures
- Table acquisition/validation: `acpi_tb_init_table_descriptor`, `acpi_tb_acquire_table`, `acpi_tb_release_table`, `acpi_tb_acquire_temp_table`, `acpi_tb_release_temp_table`, `acpi_tb_validate_table`, `acpi_tb_invalidate_table`, `acpi_tb_validate_temp_table`, `acpi_tb_verify_temp_table`.
- Root list management: `acpi_tb_resize_root_table_list`, `acpi_tb_get_next_table_descriptor`, `acpi_tb_terminate`.
- Namespace ownership and load state: `acpi_tb_delete_namespace_by_owner`, `acpi_tb_allocate_owner_id`, `acpi_tb_release_owner_id`, `acpi_tb_get_owner_id`, `acpi_tb_is_table_loaded`, `acpi_tb_set_table_loaded_flag`.
- Table load/unload surface: `acpi_tb_load_table`, `acpi_tb_install_and_load_table`, `acpi_tb_unload_table`, `acpi_tb_notify_table`.
- Private helpers `acpi_tb_compare_tables` and `acpi_tb_check_duplication`.
- Core global structure is `acpi_gbl_root_table_list` with per-table `struct acpi_table_desc`.

## Control Flow
- Descriptor setup starts with origin-aware initialization. Physical-origin tables may need temporary memory mapping to read the header and determine full length.
- Validation acquires or maps the table into `table_desc->pointer`; temp validation can intentionally limit mapping to the header when global table validation is disabled.
- Duplicate checking scans verified entries in the root table list, compares full table contents, and distinguishes “already loaded” from “known but currently unloaded”.
- Root table list growth allocates a bigger array, compacts in-use entries by nonzero address, and optionally frees the old allocated array.
- Load flow gets a validated table by index, loads its namespace objects, updates GPE ownership, and notifies the registered table handler.
- Unload flow confirms the table is marked loaded, notifies users, deletes namespace objects by owner ID under the proper locks, releases the owner ID, and clears the loaded flag.

## Dependencies
- Includes `actables.h` and `acevents.h` in addition to namespace/common headers.
- Uses OS mapping hooks `acpi_os_map_memory` and `acpi_os_unmap_memory`.
- Uses ACPICA locks and mutexes, namespace loader/deleter routines, owner-ID allocators, checksum verification, and table-install helpers defined elsewhere.

## Integration Points
- Interacts with the global ACPICA table handler via `acpi_tb_notify_table`.
- Coordinates with namespace code through `acpi_ns_load_table` and `acpi_ns_delete_namespace_by_owner`.
- `acpi_tb_install_and_load_table` and `acpi_tb_unload_table` are exported entry points for dynamic table management.

## Risks
- Table-origin flags drive mapping/unmapping behavior; a wrong origin bit would break lifetime management.
- Duplicate detection intentionally keeps unloaded tables resident in the root list, which simplifies reuse but can accumulate historical entries.
- Concurrency is nontrivial: table mutexes, namespace writer locks, and handler callbacks all participate in load/unload paths.
- `acpi_tb_install_and_load_table` stores `i` into `*table_index` even on failure after the local variable is declared but not obviously initialized on all paths, so callers may need to treat the returned index as undefined when status is failure.

## Test/Build Signals
- Built under `ACPI_TABLES`, not `ACPI_RESOURCES`, with extensive use of ACPICA tracing, errors, and exported symbols.
- No standalone tests are present; meaningful signals are successful checksum validation, duplicate-table handling, dynamic load/unload behavior, and absence of leaked mappings or owner IDs.

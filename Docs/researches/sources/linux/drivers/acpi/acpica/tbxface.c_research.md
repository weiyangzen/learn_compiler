# Research: sources/linux/drivers/acpi/acpica/tbxface.c

## Purpose
`tbxface.c` exposes the public table-oriented ACPICA interfaces: initialize the root table list, reallocate it after early boot, fetch table headers or full tables, release them, and install/remove a table-event handler.

## Important APIs/data structures
- Startup APIs: `acpi_allocate_root_table()`, `acpi_initialize_tables()`, and `acpi_reallocate_root_table()`.
- Query APIs: `acpi_get_table_header()`, `acpi_get_table()`, `acpi_get_table_by_index()`, `acpi_put_table()`.
- Event APIs: `acpi_install_table_handler()` and `acpi_remove_table_handler()`.
- Core global structure: `acpi_gbl_root_table_list`, especially its `tables`, `current_table_count`, `max_table_count`, and `flags`.

## Control flow
Initialization has two modes. If the host passes no preallocated array, `acpi_initialize_tables()` calls `acpi_allocate_root_table()` and `acpi_tb_resize_root_table_list()`. Otherwise it zeroes the host buffer and marks root-list origin/resize flags accordingly. It then discovers the RSDP through `acpi_os_get_root_pointer()` and parses the root table with `acpi_tb_parse_root_table()`.

`acpi_reallocate_root_table()` is the early-boot handoff path. With `ACPI_MTX_TABLES` held, it verifies early-boot assumptions, optionally enables deferred table validation, revalidates unverified temp descriptors, then resizes the root list into dynamically allocated storage.

Fetch operations are split by desired granularity. `acpi_get_table_header()` can return only a copied header, mapping physical-origin tables just long enough to read that header. `acpi_get_table()` and `acpi_get_table_by_index()` acquire `ACPI_MTX_TABLES` and delegate pointer lifetime to `acpi_tb_get_table()`. `acpi_put_table()` locates the matching descriptor by pointer and drops the reference via `acpi_tb_put_table()`.

## Dependencies
- Relies on `actables.h` and table-manager helpers such as `acpi_tb_resize_root_table_list()`, `acpi_tb_parse_root_table()`, `acpi_tb_verify_temp_table()`, `acpi_tb_get_table()`, and `acpi_tb_put_table()`.
- Uses OSL service `acpi_os_get_root_pointer()`.
- Serializes with `ACPI_MTX_TABLES` and `ACPI_MTX_EVENTS`.

## Integration points
This file is the external API surface for firmware-table consumers inside and outside ACPICA. It links early boot, runtime table lookup, and event subscription. The event-handler half also provides the callback target used by the install path in `tbinstal.c`.

## Risks
- Early/late boot pairing matters: the file explicitly warns that an early `acpi_get_table()` must be matched with an early `acpi_put_table()` because mapping backends can differ across stages.
- `acpi_put_table()` assumes the original descriptor still exists; if a table was uninstalled and replaced, releasing by raw pointer may no longer be safe.
- `acpi_reallocate_root_table()` logs but does not fix callers that still hold validated table mappings during early boot.

## Test/build signals
There are no dedicated tests in the file. Runtime signals include `AE_NOT_FOUND` from root-pointer discovery, `AE_SUPPORT` from unsupported reallocation cases, and explicit error logs for tables left validated during early boot. Several entry points are exported with `ACPI_EXPORT_SYMBOL` or `ACPI_EXPORT_SYMBOL_INIT`, signaling stable public API status.

# Research: sources/linux/drivers/acpi/acpica/tbxfload.c

## Purpose
`tbxfload.c` is the public load/unload layer for AML-bearing tables. It loads the namespace from the DSDT and secondary tables during startup and also supports dynamic install/load/unload for hotplug-style SSDT flows.

## Important APIs/data structures
- `acpi_load_tables()` is the main startup entry point after base subsystem initialization.
- `acpi_tb_load_namespace()` validates the DSDT, optionally copies it locally, records the original header, and loads DSDT/SSDT/PSDT/OSDT namespaces.
- Dynamic APIs: `acpi_install_table()`, `acpi_install_physical_table()`, `acpi_load_table()`, `acpi_unload_parent_table()`, and `acpi_unload_table()`.
- It works against `acpi_gbl_root_table_list`, `acpi_gbl_dsdt_index`, `acpi_gbl_DSDT`, and `acpi_gbl_root_node`.

## Control flow
Startup flow in `acpi_load_tables()` is:
1. Install default region handlers with `acpi_ev_install_region_handlers()`.
2. Load AML tables into the namespace via `acpi_tb_load_namespace()`.
3. Tolerate partial-load failure represented by `AE_CTRL_TERMINATE`.
4. Run `acpi_ns_initialize_objects()` to execute deferred declaration-time AML.

`acpi_tb_load_namespace()` runs under the table mutex while it verifies that the DSDT entry exists and validates correctly. It stores the mapped DSDT pointer globally, optionally replaces it with a copied image through `acpi_tb_copy_dsdt()`, snapshots the original header for later corruption detection, and then loads the DSDT followed by all loadable secondary AML tables. Per-table failures are logged and counted; if any occur, the function returns `AE_CTRL_TERMINATE` to indicate degraded but continued startup.

Dynamic load is split between installation-only (`acpi_install_table`, `acpi_install_physical_table`) and installation plus namespace load (`acpi_load_table`). Unload is keyed either by a namespace object's `owner_id` or by explicit table index, with DSDT unload blocked.

## Dependencies
- Table manager: `acpi_tb_install_standard_table()`, `acpi_tb_install_and_load_table()`, `acpi_tb_unload_table()`, `acpi_tb_validate_table()`.
- Namespace/event layers: `acpi_ns_load_table()`, `acpi_ns_initialize_objects()`, `acpi_ev_install_region_handlers()`.
- Mutex use around `ACPI_MTX_TABLES`.
- Uses diagnostics from `acpi_format_exception()` and `ACPI_EXCEPTION`.

## Integration points
This file is the bridge from raw installed tables to executable AML namespace content. It integrates tightly with:
- `tbutils.c` and `tbfadt.c` for table indexing and DSDT preparation;
- namespace loading/execution in `acnamesp` and `acinterp`;
- hotplug or host-directed table injection through exported dynamic APIs.

## Risks
- Partial namespace load is explicitly allowed; callers must not interpret `AE_OK` or `AE_CTRL_TERMINATE` as equivalent health levels.
- Dynamic load does not copy caller-provided virtual tables, so caller lifetime guarantees matter.
- Unload logic assumes namespace-node `owner_id` still corresponds to the originating table descriptor; the source comment notes this may change in the future.
- `acpi_unload_table()` hard-codes table index `1` as the DSDT owner case, which is compact but brittle if surrounding invariants change elsewhere.

## Test/build signals
No tests are embedded. Good runtime signals are the success/failure counters in `acpi_tb_load_namespace()`, exception logs around DSDT/table load failure, and the final `acpi_gbl_namespace_initialized` transition. Many entry points are public exports, so build breakage here would surface quickly in consumers.

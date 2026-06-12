# Research: sources/linux/drivers/acpi/acpica/nsload.c

**Purpose**
This file loads AML tables into the namespace, coordinates owner-ID allocation and rollback, and then triggers table object initialization. It also contains obsolete/future subtree unload paths behind compile-time guards.

**Important APIs/Data Structures**
- `acpi_ns_load_table(u32 table_index, struct acpi_namespace_node *node)`.
- `acpi_ns_load_namespace()` under `ACPI_OBSOLETE_FUNCTIONS`.
- `acpi_ns_unload_namespace(...)` and `acpi_ns_delete_subtree(...)` under `ACPI_FUTURE_IMPLEMENTATION`.
- Uses table owner IDs stored in `acpi_gbl_root_table_list`.

**Control Flow**
`acpi_ns_load_table` first checks whether the table is already marked loaded, then allocates an owner ID and parses the table into the namespace with `acpi_ns_parse_table`. On parse failure it deletes all namespace objects owned by that table and releases the owner ID. On success it sets the loaded flag, enters the interpreter, calls `acpi_ds_initialize_objects` for control-method parsing / object setup, and returns that status. The obsolete namespace-loader wraps this for DSDT/SSDT/PSDT discovery. The future unload code walks a subtree and deletes all children before removing the root handle.

**Dependencies**
Depends on table manager APIs, namespace parsing, owner-based deletion from `nsalloc.c`, and interpreter-side object initialization.

**Integration Points**
This file is the top-level table-to-namespace ingestion path. Its rollback behavior relies on owner IDs assigned during node installation, and its success path feeds directly into initialization logic in `nsinit.c`.

**Risks**
Partial-load cleanup is the main correctness hazard: owner IDs must be consistent or failed table loads will leak or over-delete namespace objects. Re-loading rules also affect table hotplug and firmware override scenarios.

**Test/Build Signals**
Strong test targets are duplicate-load rejection, parse-failure rollback, object initialization after successful load, and guarded legacy/future code paths when those compile options are enabled.

# Research: sources/linux/drivers/acpi/acpica/dsinit.c

## Purpose

`dsinit.c` performs the namespace-object initialization walk after a table has been loaded. Its main jobs are eager operation-region initialization and optional auto-serialization analysis for methods that create named objects.

## Important APIs and Data Structures

- `acpi_ds_initialize_objects`: public entry point for initializing all objects owned by a newly loaded table subtree.
- `static acpi_ds_init_one_object`: per-node namespace walker callback.
- `struct acpi_init_walk_info`: accumulates owner ID, table index, total object count, device count, op-region count, method counts, and serialization statistics.
- `struct acpi_namespace_node` and attached `union acpi_operand_object` method objects.

## Control Flow

- `acpi_ds_initialize_objects` resolves the table owner ID from `table_index`, zeroes an `acpi_init_walk_info`, and performs an `acpi_ns_walk_namespace` over the supplied subtree without taking the namespace reader lock.
- The walker ignores nodes not owned by the target table owner ID.
- For region nodes, it invokes `acpi_ds_initialize_region` and records region counts while logging but otherwise ignoring failures.
- For method nodes, it counts methods, skips already serialized methods, and, if `acpi_gbl_auto_serialize_methods` is enabled, invokes `acpi_ds_auto_serialize_method` to parse-scan for named-opcode creation. Methods that become serialized are counted separately.
- Device nodes are counted for summary output.
- After the walk, the function retrieves the table header and prints a summary, with extra raw debug output when the table is the DSDT.

## Dependencies

- Table/owner services: `acpi_tb_get_owner_id`, `acpi_get_table_by_index`.
- Namespace walking: `acpi_ns_walk_namespace`.
- Region initialization: `acpi_ds_initialize_region` from `dsopcode.c`.
- Method auto-serialization: `acpi_ds_auto_serialize_method` from `dsmethod.c`.
- Global option `acpi_gbl_auto_serialize_methods`.

## Integration Points

- This file is part of ACPICA table-load finalization, after namespace objects exist but before all runtime access occurs.
- It ties together region support from `dsopcode.c` and method-analysis support from `dsmethod.c`.
- The owner-ID filtering makes it table-scoped rather than a whole-namespace pass, which is important for incremental table loads.

## Risks

- Errors during region initialization or method analysis are intentionally non-fatal to avoid aborting the namespace walk, which improves robustness but can hide partial initialization problems.
- Auto-serialization is heuristic; it marks methods serialized based on parse-time detection of named-object creation rather than on actual blocking behavior.
- Because the namespace walk avoids the usual reader lock, it assumes the broader table-load context is providing the required safety.

## Test and Build Signals

- Debug output summarizes object, device, region, and method counts plus serialization conversions, making it the primary runtime validation signal.
- DSDT detection changes output style but not semantics.
- There are no self-tests; success is inferred from initialized regions and correctly serialized methods in later execution.

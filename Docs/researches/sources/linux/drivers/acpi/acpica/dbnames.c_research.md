# Research: sources/linux/drivers/acpi/acpica/dbnames.c

## Purpose

`dbnames.c` contains AML debugger commands for exploring and validating the ACPI namespace. It manages debugger scope changes, namespace dumps, object-type summaries, field display, predefined-name auditing, integrity checks, reference finding, and bus-oriented device inspection.

## Important APIs and Data Structures

- `acpi_db_set_scope`, `acpi_db_dump_namespace`, `acpi_db_dump_namespace_paths`, `acpi_db_dump_namespace_by_owner`: top-level namespace navigation and dump commands.
- `acpi_db_find_name_in_namespace`, `acpi_db_display_objects`, `acpi_db_display_fields`: search and typed-display commands.
- `acpi_db_check_predefined_names`, `acpi_db_check_integrity`, `acpi_db_find_references`, `acpi_db_get_bus_info`: validation and inspection commands.
- `acpi_db_object_types[]`: debugger argument table that maps command strings onto ACPI object types.
- `struct acpi_walk_info`, `struct acpi_region_walk_info`, `struct acpi_integrity_info`, `struct acpi_object_info`: lightweight contexts used by namespace walkers.
- `struct acpi_namespace_node`, `struct acpi_device_info`, `union acpi_predefined_info`: key namespace and metadata structures surfaced during reporting.

## Control Flow

- Scope changes normalize the incoming namestring, validate it against either the root or current debugger scope, then append it to `acpi_gbl_db_scope_buf` and update `acpi_gbl_db_scope_node`.
- Namespace dump commands select a subtree and depth, switch debugger output routing with `acpi_db_set_output_destination`, then delegate actual formatting to `acpi_ns_dump_objects` or `acpi_ns_dump_object_paths`.
- Name lookup pads the user string to a four-character ACPI nameseg, uppercases it, and walks the entire namespace with wildcard-aware matching. Matching nodes have their full pathname and object summary printed.
- Predefined-name checking walks all nodes, filters through `acpi_ut_match_predefined_method`, prints expected argument/return type metadata, and invokes `acpi_ns_check_acpi_compliance`.
- Object summaries either count all types through `acpi_db_walk_for_object_counts` or print full-path matches for a selected type via `acpi_walk_namespace`.
- Field display evaluates region fields in a chosen address space and prints returned integers or buffers.
- Integrity and reference commands walk every node and validate descriptor types, namesegs, aliases, attached objects, and object-pointer references.
- Bus reporting filters to `Device` and `Processor` nodes that expose `_PRT`, then prints path, bridge/device metadata, and common IDs from `acpi_get_object_info`.

## Dependencies

- Namespace walkers and dump helpers: `acpi_walk_namespace`, `acpi_ns_dump_objects`, `acpi_ns_dump_one_object`, `acpi_ns_dump_object_paths`.
- Name and path helpers: `acpi_db_prep_namestring`, `acpi_ns_get_node`, `acpi_ns_handle_to_pathname`, `acpi_ns_get_normalized_pathname`.
- Predefined metadata and compliance checks: `acpi_ut_match_predefined_method`, `acpi_ut_get_expected_return_types`, `acpi_ns_check_acpi_compliance`.
- Object evaluation and identification: `acpi_evaluate_object`, `acpi_get_object_info`, `acpi_get_handle`.
- Shared debugger state: `acpi_gbl_db_scope_buf`, `acpi_gbl_db_scope_node`.

## Integration Points

- This file is a core backend for debugger commands that inspect namespace topology after ACPICA table load and object initialization.
- `acpi_db_display_fields` depends on field objects created by `dsfield.c` and initialized/evaluated by `dsargs.c` and `dsopcode.c`.
- Predefined-name inspection complements execution-oriented checks in `dbmethod.c` and `dbtest.c`.
- Bus inspection bridges namespace data to device metadata produced by ACPICA object-info services and `_PRT` presence checks.

## Risks

- Many commands walk the entire namespace, so they can be expensive or noisy on firmware images with large tables.
- `acpi_db_display_fields` evaluates field objects to print values, which may trigger interpreter work and hardware access depending on backing regions.
- Scope buffer management relies on safe concatenation but still depends on user-provided namestring normalization; malformed or deeply nested inputs mainly fail with debug output rather than richer recovery.
- Reference finding only checks direct node/object attachments, not arbitrary subobject graphs, so it can under-report aliasing relationships.

## Test and Build Signals

- The file is debugger-only and primarily validated through interactive command output.
- Success signals are printed summaries: counts of predefined names, namespace object totals, verified node/object counts, and bus/device metadata.
- Build-time behavior depends on normal ACPICA debugger support rather than special feature flags, though some outputs become richer when broader interpreter and predefined-name support is enabled.

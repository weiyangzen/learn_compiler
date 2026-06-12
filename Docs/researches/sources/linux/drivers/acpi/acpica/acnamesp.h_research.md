# Research: sources/linux/drivers/acpi/acpica/acnamesp.h

## Purpose
`acnamesp.h` defines the ACPICA namespace subsystem interface. It covers namespace creation, lookup, walking, table loading, evaluation entry points, path manipulation, object attachment, return-value validation/repair, and search/install helpers.

## Important APIs/Data Structures
- Load and initialization: `acpi_ns_root_initialize()`, `acpi_ns_load_namespace()`, `acpi_ns_load_table()`, `acpi_ns_initialize_objects()`, `acpi_ns_initialize_devices()`.
- Lookup and search: `acpi_ns_lookup()`, `acpi_ns_search_and_enter()`, `acpi_ns_search_one_scope()`, `acpi_ns_get_node()`.
- Walking and dump helpers: `acpi_ns_walk_namespace()`, `acpi_ns_dump_objects()`, `acpi_ns_dump_object_paths()`.
- Evaluation and validation: `acpi_ns_evaluate()`, `acpi_ns_check_argument_count()`, `acpi_ns_check_return_value()`, `acpi_ns_check_package()`, `acpi_ns_complex_repairs()`.
- Object/path management: `acpi_ns_attach_object()`, `acpi_ns_attach_data()`, `acpi_ns_handle_to_pathname()`, `acpi_ns_internalize_name()`, `acpi_ns_externalize_name()`.

## Control Flow
Namespace flow starts with root initialization and table loading, then proceeds through two-pass parse/execute paths, name lookup during method execution, and post-evaluation validation/repair for predefined ACPI interfaces. Pathname helpers translate between AML-internal and external string formats for diagnostics and external consumers.

## Dependencies
The header depends on namespace nodes, operand objects, evaluate-info records, walk state, namestring info, and repair metadata defined elsewhere in ACPICA.

## Integration Points
It integrates with parser load passes, the dispatcher/interpreter, predefined-name validation, debugger dumps, and any external ACPICA API that resolves names or handles.

## Risks
Namespace logic is sensitive to scope rules, temporary nodes, parent searches, and return-value repair. Bugs can show up as wrong object resolution, incorrect predefined-method diagnostics, or namespace corruption during table load/unload.

## Test/Build Signals
The corresponding `ns*.o` object family in the Makefile provides the build signal. Runtime signals include successful table load, correct name resolution, and consistent predefined-method validation across real firmware.

# Research: sources/linux/drivers/acpi/acpica/dbtest.c

## Purpose

`dbtest.c` houses active AML debugger tests. It exercises namespace objects by reading, writing, restoring, and comparing values through AML helper methods, and it can also batch-evaluate predefined ACPI names with default arguments shaped by the spec metadata.

## Important APIs and Data Structures

- `acpi_db_execute_test`: dispatches `OBJECTS` and `PREDEFINED` test subcommands.
- `acpi_db_test_all_objects`, `acpi_db_test_one_object`: namespace-wide data-object testing pipeline.
- Type-specific helpers: `acpi_db_test_integer_type`, `acpi_db_test_buffer_type`, `acpi_db_test_string_type`, `acpi_db_test_package_type`, `acpi_db_test_field_unit_type`.
- AML-mediated accessors: `acpi_db_read_from_object`, `acpi_db_write_to_object`.
- Predefined-name executors: `acpi_db_evaluate_all_predefined_names`, `acpi_db_evaluate_one_predefined_name`.
- `read_handle` and `write_handle`: cached handles for debugger-installed control methods `\\_T98` and `\\_T99`.
- `struct acpi_db_execute_walk`, `struct acpi_namespace_node`, `union acpi_object`, `union acpi_operand_object`.

## Control Flow

- `acpi_db_execute_test` maps the user subcommand and either runs the object exerciser or the predefined-name evaluator.
- `acpi_db_test_all_objects` lazily installs two special AML methods used to read/write arbitrary namespace objects, resolves their handles once, then walks the full namespace with `acpi_db_test_one_object`.
- `acpi_db_test_one_object` normalizes many concrete namespace types into major test categories: integer, string, buffer, package, and field-unit. Unsupported types are ignored.
- Integer, buffer, and string tests all follow the same pattern: read the original value through the AML helper, print a summary, write a new test value, read back and compare, restore the original value, and read back again to verify restoration.
- Package testing is read-only and only reports element count.
- Field-unit testing bypasses the AML helper methods and directly uses `acpi_ex_read_data_from_field` and `acpi_ex_write_data_to_field` under interpreter and namespace mutexes for supported address spaces.
- Predefined-name evaluation walks all nodes, filters for predefined names, derives argument counts and types from `acpi_predefined_info`, synthesizes default argument objects, calls `acpi_evaluate_object`, and stops early if the requested maximum count is reached.

## Dependencies

- Namespace walking and lookup: `acpi_walk_namespace`, `acpi_get_handle`.
- AML method installation/evaluation: `acpi_install_method`, `acpi_evaluate_object`.
- Predefined metadata: `acpi_ut_match_predefined_method`, `METHOD_GET_ARG_COUNT`, `METHOD_GET_NEXT_TYPE`.
- Field I/O and locking: `acpi_ex_read_data_from_field`, `acpi_ex_write_data_to_field`, `acpi_ut_acquire_mutex`, `acpi_ut_release_mutex`.
- Shared debugger execution signaling: `acpi_gbl_method_executing`.

## Integration Points

- This file is one of the few debugger modules that actively mutates namespace data, so it exercises the interpreter, field I/O layer, and method invocation path together.
- Read/write helpers rely on ACPICA-installed AML snippets, which keeps the tests close to real interpreter behavior instead of directly poking internal structures.
- Predefined-name execution overlaps conceptually with `dbmethod.c`, but `dbtest.c` is the stronger spec-aware execution path because it synthesizes argument types, not just counts.

## Risks

- The object exerciser intentionally writes temporary values into live namespace data and fields, so it can trigger firmware side effects or interact poorly with hardware-backed regions.
- Restoration logic assumes round-trip reads are stable; flaky firmware or side-effectful fields can cause mismatches unrelated to ACPICA bugs.
- Predefined-name default arguments are placeholders, not semantically rich inputs, so failures may indicate argument quality issues rather than implementation defects.
- The field-unit path only supports a limited set of address spaces and silently treats others as unsupported.

## Test and Build Signals

- This file is itself a manual test harness rather than a passive helper.
- Positive signals are printed mismatches, read/write failures, element counts, and the final number of predefined names evaluated.
- Because it depends on installed debugger AML methods and interpreter execution, build/runtime support for the AML debugger is required for the main object tests to function.

# Research: sources/linux/drivers/acpi/acpica/acdispat.h

## Purpose
`acdispat.h` defines the dispatcher-side interface between AML parsing, namespace loading, and interpreter execution. It is the prototype map for the `ds*` ACPICA files that bridge parse objects into executable runtime objects and method state.

## Important APIs/Data Structures
- Dynamic argument evaluation: `acpi_ds_get_buffer_field_arguments()`, `acpi_ds_get_region_arguments()`, `acpi_ds_get_package_arguments()`.
- Control-op execution hooks: `acpi_ds_exec_begin_control_op()` and `acpi_ds_exec_end_control_op()`.
- Field creation and initialization: `acpi_ds_create_field()`, `acpi_ds_create_bank_field()`, `acpi_ds_create_index_field()`, `acpi_ds_init_field_objects()`.
- Load passes: `acpi_ds_init_callbacks()`, `acpi_ds_load1_begin_op()`, `acpi_ds_load2_begin_op()`, and their end hooks.
- Method/operand state helpers: `acpi_ds_store_object_to_local()`, `acpi_ds_call_control_method()`, `acpi_ds_begin_method_execution()`, `acpi_ds_resolve_operands()`, `acpi_ds_scope_stack_push()`.

## Control Flow
The dispatcher mediates multiple phases. Load pass 1 creates namespace entries, load pass 2 resolves later dependencies, and execute mode evaluates parse objects into runtime operands and method side effects. During execution it also manages locals/args, field-object setup, implicit returns, and operand creation/resolution before handing work to interpreter logic.

## Dependencies
The entire header depends on `struct acpi_walk_state`, `union acpi_parse_object`, `union acpi_operand_object`, `struct acpi_namespace_node`, and generic-state structures. It is tightly coupled to parser and interpreter internals.

## Integration Points
Its consumers are the `ds*.o` files listed in the ACPICA Makefile, plus parser code that installs dispatcher callbacks during table load or method execution.

## Risks
This is a lifecycle boundary header, so risks cluster around phase confusion: creating namespace objects too early or too late, evaluating operands before the namespace is ready, or mishandling locals/implicit returns across nested methods.

## Test/Build Signals
The strongest signal is that the dispatcher object files compile and that ACPICA can perform both namespace load passes and method execution. Failures driven by this interface usually appear as parse-time namespace bugs or runtime method-evaluation errors.

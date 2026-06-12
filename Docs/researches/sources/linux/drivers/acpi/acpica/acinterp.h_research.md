# Research: sources/linux/drivers/acpi/acpica/acinterp.h

## Purpose
`acinterp.h` declares the ACPICA AML interpreter interfaces. It covers object conversion, opcode execution helpers, field access, mutex and event operations, region handlers, store/resolve logic, tracing, and debug-dump support.

## Important APIs/Data Structures
- `acpi_ex_convert_to_integer()`, `acpi_ex_convert_to_buffer()`, and `acpi_ex_convert_to_target_type()` define operand coercion.
- Field and region I/O helpers include `acpi_ex_read_data_from_field()`, `acpi_ex_insert_into_field()`, and `acpi_ex_access_region()`.
- Opcode executors are split by operand signature: `acpi_ex_opcode_1A_0T_1R()`, `acpi_ex_opcode_2A_1T_1R()`, `acpi_ex_opcode_6A_0T_1R()`, and related families.
- Store and resolution are handled by `acpi_ex_resolve_operands()`, `acpi_ex_store()`, and `acpi_ex_store_object_to_node()`.
- Default region handlers such as `acpi_ex_system_memory_space_handler()` and `acpi_ex_embedded_controller_space_handler()` are declared here.

## Control Flow
Interpreter flow generally runs as: resolve operands from parse objects, convert them to expected runtime types, execute the opcode-specific helper, then store results or side effects into namespace nodes, fields, or target references. Separate helpers handle system primitives such as sleep, stall, mutex wait, event signaling, and notification dispatch.

## Dependencies
This header is tightly coupled to `struct acpi_walk_state`, `union acpi_operand_object`, `union acpi_parse_object`, and `struct acpi_namespace_node`. It also depends on tracing, region, and system-service abstractions defined elsewhere in ACPICA.

## Integration Points
It is the interface surface for the `ex*.o` interpreter files, and it is called by the dispatcher and parser layers after namespace/load resolution is complete.

## Risks
The interpreter is type-sensitive and side-effect heavy. Risks include operand coercion bugs, incorrect store semantics, region-access corruption, leaked mutex ownership, and divergence between opcode metadata and executor expectations.

## Test/Build Signals
Build signals come from the large `ex*.o` object family in the ACPICA Makefile. Runtime signals are method execution correctness, region I/O behavior, and stable tracing/debug output in debug-enabled builds.

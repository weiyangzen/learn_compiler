# Research: sources/linux/drivers/acpi/acpica/dbdisply.c

## Purpose
`dbdisply.c` implements AML debugger display commands. It decodes arbitrary object targets, prints current method execution state, displays locals/arguments/results/call trees, reports object type information, and shows system handler and GPE state.

## Important APIs/Data Structures
- `acpi_db_decode_and_display_object` is the main object dump entry point for the `DUMP` command.
- `acpi_db_display_method_info`, `acpi_db_display_locals`, `acpi_db_display_arguments`, `acpi_db_display_results`, and `acpi_db_display_calling_tree` inspect current `struct acpi_walk_state`.
- `acpi_db_display_object_type` calls `acpi_get_object_info` and prints power-state/HID/UID/CID metadata for a handle.
- Internal helpers `acpi_db_get_pointer` and `acpi_db_dump_parser_descriptor` support raw pointer decoding and parser-op formatting.
- `acpi_gbl_space_id_list[]` enumerates predefined address-space IDs for handler display.
- `struct acpi_handler_info` and `acpi_gbl_handler_list[]` map debugger output labels to global handler pointers.
- `acpi_db_display_result_object` and `acpi_db_display_argument_object` are single-step display hooks gated by debugger thread ownership and `acpi_gbl_cm_single_step`.

## Control Flow
- `acpi_db_decode_and_display_object` first determines whether the target is a numeric pointer or namestring.
- For numeric input, it validates readability, inspects the descriptor type, and branches into namespace-node dump, operand-object dump, parser-op dump, or raw-memory dump.
- For namestring input, it resolves to a namespace node, prints the pathname, dumps the node, then dumps any attached internal object.
- Current-method inspection functions retrieve the active walk state from `acpi_gbl_current_walk_list` and print specialized views of that structure.
- Result/argument single-step hooks are intentionally silent unless the current thread is the debugger thread and single-step mode is active.

## Dependencies
- Includes `amlcode.h`, `acdispat.h`, `acnamesp.h`, `acparser.h`, `acinterp.h`, `acevents.h`, and `acdebug.h`.
- Depends on ACPICA dump helpers such as `acpi_ex_dump_object_descriptor`, `acpi_ex_dump_namespace_node`, `acpi_ps_get_opcode_info`, and namespace-name lookup helpers.
- GPE display depends on full hardware/event support rather than reduced-hardware builds.

## Integration Points
- `dbinput.c` routes commands like `DUMP`, `INFORMATION`, `ARGS`, `LOCALS`, `RESULTS`, `TREE`, `TYPE`, `HANDLERS`, and `GPES` into this module.
- The interpreter/debugger interface uses `acpi_db_display_result_object` and `acpi_db_display_argument_object` during single-step execution.
- Opcode statistics in `acpi_db_display_method_info` rely on AML opcode classification from `amlcode.h`.

## Risks
- Raw pointer decoding is intentionally permissive for debugging, so safety depends on `acpi_os_readable` checks and descriptor-type validation.
- Method-state display assumes a live current walk state; misuse outside execution returns graceful messages, but stale walk-state assumptions would be dangerous.
- The module crosses parser, interpreter, namespace, and event subsystems, so internal structure layout changes can invalidate its displays quickly.

## Test/Build Signals
- `#if (!ACPI_REDUCED_HARDWARE)` around GPE support marks a clear build-dependent feature split.
- The file is rich in introspection logic, so single-step execution, object dumping, and handler/GPE enumeration are the natural runtime validation paths.
- Method-info statistics depend on opcode-class correctness, making this module a secondary consumer that can expose `amlcode.h` classification regressions.

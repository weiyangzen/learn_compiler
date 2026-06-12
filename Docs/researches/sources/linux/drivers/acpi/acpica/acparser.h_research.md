# Research: sources/linux/drivers/acpi/acpica/acparser.h

## Purpose
`acparser.h` declares the AML parser subsystem interfaces and parse-mode flags. It is the public internal contract for turning AML byte streams into parse trees, walking those trees, and running parser-driven execution for methods or tables.

## Important APIs/Data Structures
- Parse-mode flags: `ACPI_PARSE_LOAD_PASS1`, `ACPI_PARSE_LOAD_PASS2`, `ACPI_PARSE_EXECUTE`, `ACPI_PARSE_DEFERRED_OP`, `ACPI_PARSE_DISASSEMBLE`, and tree-deletion flags.
- External execution entry points: `acpi_ps_execute_method()` and `acpi_ps_execute_table()`.
- Argument parsing helpers: `acpi_ps_get_next_simple_arg()`, `acpi_ps_get_next_namepath()`, `acpi_ps_get_next_arg()`.
- Parse-object lifecycle helpers: `acpi_ps_create_op()`, `acpi_ps_build_named_op()`, `acpi_ps_complete_op()`, `acpi_ps_complete_final_op()`.
- Parse-loop and walk helpers: `acpi_ps_parse_aml()`, `acpi_ps_parse_loop()`, `acpi_ps_walk_parsed_aml()`, `acpi_ps_delete_parse_tree()`.

## Control Flow
The parser supports multiple modes. It can do load pass 1 or 2 for namespace construction, execute AML in method context, or assist disassembly. Parsing proceeds by reading opcodes, consuming grammar-defined arguments, pushing and popping scope state, building parse objects, and then handing completed operations to dispatcher callbacks or parse-tree walkers.

## Dependencies
It depends on `struct acpi_parse_state`, `struct acpi_walk_state`, `union acpi_parse_object`, `union acpi_operand_object`, and opcode metadata arrays such as `acpi_gbl_short_op_index` and `acpi_gbl_long_op_index`.

## Integration Points
This header ties together the `ps*.o` parser files with dispatcher callbacks, namespace load passes, interpreter entry points, and optional disassembler/debug tree-display routines.

## Risks
Risks center on ambiguous AML constructs and lifecycle flags: deferred ops, possible-method-call parsing, scope-stack correctness, and whether a parse tree is owned and deleted in the right mode. Bugs here often cascade into namespace or interpreter failures.

## Test/Build Signals
The parser object files in the Makefile are the build signal. Runtime validation comes from correct table loading, method execution, and parse-tree walking across real AML, especially for deferred or scope-heavy constructs.

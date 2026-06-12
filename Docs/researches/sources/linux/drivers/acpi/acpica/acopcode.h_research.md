# Research: sources/linux/drivers/acpi/acpica/acopcode.h

## Purpose
`acopcode.h` defines the compressed argument metadata for AML opcodes. It is the declarative grammar/runtime map that the parser and interpreter use to understand what each opcode consumes at parse time and what operand types it expects at execution time.

## Important APIs/Data Structures
- Opcode-range constants: `MAX_EXTENDED_OPCODE`, `NUM_EXTENDED_OPCODE`, reserved internal markers like `_UNK`, `_ASC`, and `_PFX`.
- Parse-time encodings: `ARGP_*` macros for nearly every AML opcode, such as `ARGP_METHOD_OP`, `ARGP_FIELD_OP`, and `ARGP_LOAD_TABLE_OP`.
- Runtime encodings: `ARGI_*` macros such as `ARGI_STORE_OP`, `ARGI_NOTIFY_OP`, `ARGI_TO_STRING_OP`, and many invalid-opcode markers for non-runtime constructs.
- These macros are consumed by the master opcode table declared elsewhere as `struct acpi_opcode_info`.

## Control Flow
This file drives a two-stage control flow indirectly. During parsing, the `ARGP_*` encodings tell ACPICA how to consume AML bytes into parse objects. During execution, the `ARGI_*` encodings tell the interpreter how many operands to prepare and what runtime categories they must satisfy.

## Dependencies
It depends on the list-construction macros from `acmacros.h` and on opcode-table consumers like `psopcode.c`. It is also aligned with the executor families declared in `acinterp.h`.

## Integration Points
The parser, dispatcher, interpreter, and ASL compiler all integrate with this metadata. Any component that decodes AML opcodes or validates operand shape depends on these definitions staying accurate.

## Risks
The primary risk is metadata drift from the AML spec or from ACPICA executor expectations. A bad compressed argument list can produce misparsed AML, wrong operand preparation, or invalid runtime type checks that are difficult to diagnose.

## Test/Build Signals
The file is compile-time only, so signals are indirect: parser/interpreter builds, opcode-table generation, and runtime success executing real AML methods. Breakage here often appears as widespread method parse or execution failures.

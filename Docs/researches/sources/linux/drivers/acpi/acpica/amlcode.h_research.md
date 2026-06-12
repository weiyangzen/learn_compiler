# Research: sources/linux/drivers/acpi/acpica/amlcode.h

## Purpose
`amlcode.h` codifies the AML instruction set and parser/interpreter classification metadata derived from the ACPI specification. It is the shared vocabulary for recognizing opcodes, decoding argument types, classifying operator behavior, and interpreting AML method/field flags.

## Important APIs/Data Structures
- Primary opcode macros define one-byte and extended AML opcodes such as `AML_NAME_OP`, `AML_METHOD_OP`, `AML_PACKAGE_OP`, `AML_IF_OP`, `AML_RETURN_OP`, `AML_REGION_OP`, and `AML_FIELD_OP`.
- Internal opcode macros like `AML_INT_NAMEPATH_OP`, `AML_INT_METHODCALL_OP`, and `AML_INT_RETURN_VALUE_OP` represent parser/interpreter-only synthetic operations.
- Parser argument-type constants `ARGP_*` define grammar-level operand expectations such as `ARGP_NAMESTRING`, `ARGP_PKGLENGTH`, `ARGP_TERMLIST`, and `ARGP_DATAOBJ`.
- Interpreter argument-type constants `ARGI_*` define resolved runtime expectations such as `ARGI_INTEGER`, `ARGI_BUFFER`, `ARGI_PACKAGE`, `ARGI_TARGETREF`, and `ARGI_COMPLEXOBJ`.
- Opcode-flag macros like `AML_HAS_ARGS`, `AML_HAS_TARGET`, `AML_HAS_RETVAL`, `AML_NAMED`, `AML_FIELD`, and `AML_NO_OPERAND_RESOLVE` express semantic traits.
- Dispatch-type macros `AML_TYPE_EXEC_*`, plus the broader `AML_TYPE_*` and `AML_CLASS_*` constants, organize opcodes for parser/interpreter front-end dispatch.
- Enums such as `AML_MATCH_OPERATOR`, `AML_ACCESS_TYPE`, `AML_LOCK_RULE`, `AML_UPDATE_RULE`, and `AML_ACCESS_ATTRIBUTE` encode field/match semantics.
- Method flag masks `AML_METHOD_ARG_COUNT`, `AML_METHOD_SERIALIZED`, and `AML_METHOD_SYNC_LEVEL` decode the AML method-flags byte.

## Control Flow
- The parser first identifies raw opcodes using the numeric definitions in this file.
- Opcode tables elsewhere can then classify those opcodes by `AML_TYPE_*` and `AML_CLASS_*`, letting shared dispatch code handle families of operators with similar argument/target/return structure.
- Grammar parsing uses `ARGP_*` values to consume raw AML syntax, while the interpreter later uses `ARGI_*` values to enforce runtime operand rules after name resolution and implicit conversions.
- Field access, method execution, and match operations all depend on mask/enum decoding defined here rather than ad hoc bit handling.

## Dependencies
- Depends on ACPICA base integer typedefs such as `u8`, `u16`, and `u32`.
- Is intentionally specification-facing and does not include function prototypes; consumers are parser, interpreter, disassembler, and debugger code that need opcode constants.

## Integration Points
- Parser and interpreter logic use these constants to classify current AML operations and operand expectations.
- Disassembler/debugger code includes this header so displayed opcode names and structural statistics line up with interpreter semantics.
- Field-unit handling and method decoding across ACPICA rely on the field/method flag masks defined here.

## Risks
- These numeric constants are protocol definitions. Any accidental change breaks compatibility with AML bytecode.
- Parser and interpreter type systems are intentionally separate (`ARGP_*` vs `ARGI_*`); confusing them would create subtle semantic bugs.
- The dispatch-type values are coupled to external opcode-info tables, as the file notes explicitly. Reordering them without updating the table is high risk.

## Test/Build Signals
- The file is pure definitions, so build validation comes from parser/interpreter/disassembler code compiling and behaving consistently.
- Comments explicitly warn that dispatch-table types must stay synchronized, which is a strong maintenance signal.
- Coverage should include opcode parsing, field decoding, method-flag decoding, and disassembler/debugger rendering because all consume the same constants.

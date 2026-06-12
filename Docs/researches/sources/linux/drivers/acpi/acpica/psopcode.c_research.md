# Research: sources/linux/drivers/acpi/acpica/psopcode.c

## Purpose
`psopcode.c` is a pure metadata module. It defines the master AML opcode description table that the ACPICA parser and interpreter use to classify every AML opcode by name, operand template, object type, class, execution form, and behavioral flags.

## Important APIs/Data Structures
- `acpi_gbl_aml_op_info[AML_NUM_OPCODES]` is the sole substantive artifact in this file.
- Each entry is a `struct acpi_opcode_info` built through the `ACPI_OP(...)` macro and records parser args, interpreter args, object type, opcode class, opcode type, and flags.
- The long comment block categorizes flags such as `AML_NSOBJECT`, `AML_NSOPCODE`, `AML_NSNODE`, `AML_NAMED`, `AML_DEFER`, and field-related opcode classes.

## Control Flow
- There is no executable control flow in this file. Behavior is table-driven.
- Consumers index into `acpi_gbl_aml_op_info` indirectly through mapping tables in `psopinfo.c`.
- The table encodes semantic decisions such as which opcodes create namespace objects, which ones defer body parsing, and which ones are executable versus literal.

## Dependencies
- Includes `acopcode.h` and `amlcode.h` for opcode constants, macro definitions, and enum/type declarations needed to populate the table.
- Depends on `struct acpi_opcode_info` definitions from the parser headers and on consistent opcode numbering across the ACPICA tree.

## Integration Points
- `psopinfo.c` returns pointers into this table for parser and disassembler consumers.
- Parser object construction, argument decoding, target marking, scope-opening decisions, and interpreter dispatch all derive behavior from the flags and classes stored here.
- Any change here can affect nearly every AML path because the parser is intentionally driven by opcode metadata instead of hard-coded switch tables alone.

## Risks
- The table is dense and manually curated; a single misplaced flag can silently change parser or interpreter semantics across many call sites.
- Metadata consistency matters across multiple modules. If opcode constants, index tables, and this master table drift apart, lookup will still compile but return wrong descriptors.
- Because this file contains no executable checks, many mistakes surface only as indirect parser or interpreter failures.

## Test/Build Signals
- The exhaustive comment taxonomy is itself a maintenance signal: this table is expected to be authoritative.
- There are no runtime functions here, so compile success only proves structural consistency, not semantic correctness.
- Practical validation comes from parser/disassembler coverage that exercises broad AML opcode variety.

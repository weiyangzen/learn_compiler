# Research: sources/linux/drivers/acpi/acpica/exoparg6.c

## Purpose
Implements the small set of AML opcodes that consume six operands: `Match` and `LoadTable`. It also contains the low-level comparison helper used by `Match`.

## Important APIs/Data Structures
- `acpi_ex_do_match` evaluates AML match operators (`MTR`, `MEQ`, `MLE`, `MLT`, `MGE`, `MGT`) against a package element and a match object.
- `acpi_ex_opcode_6A_0T_1R` is the public executor entry point.
- `union acpi_operand_object` package elements are traversed directly via `package.elements[index]`.
- Logical comparison work is delegated to `acpi_ex_do_logical_op`; table loading is delegated to `acpi_ex_load_table_op`.

## Control Flow
`acpi_ex_do_match` rewrites the match equation so existing logical comparison helpers apply the desired implicit-conversion rules, then negates results for the inclusive forms. `acpi_ex_opcode_6A_0T_1R` validates both match operators, checks the starting index against the package length, initializes the default return value to all ones, and then linearly scans package elements. Null package slots are skipped; each non-null element must satisfy both match predicates to terminate the search and return the matching index. The alternate opcode path simply routes `LoadTable` to the table loader and returns whatever object it creates.

## Dependencies
Uses `accommon.h`, `acinterp.h`, `acparser.h`, and `amlcode.h`. It relies on common logical-operation code and on the table-loading path elsewhere in ACPICA.

## Integration Points
`Match` is reached after dispatcher operand resolution has already guaranteed a package and match terms. `LoadTable` bridges from AML execution into ACPICA table management, returning a reference-like handle object for later use by unload/store logic.

## Risks
The `Match` implementation intentionally inverts operand order before calling the logical helper; that is correct but non-obvious and easy to break during refactoring. Package traversal assumes element types can be implicitly compared by `acpi_ex_do_logical_op`, so malformed conversions or unexpected element types surface indirectly as failed matches rather than richer diagnostics.

## Test/Build Signals
The file has strong operand-value diagnostics for invalid match operators and package-bound overruns. Useful runtime coverage is AML that exercises every match opcode flavor, null package members, not-found semantics (`0xFFFFFFFFFFFFFFFF`), and `LoadTable` success/failure propagation.

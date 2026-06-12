# Research: sources/linux/drivers/acpi/acpica/exmisc.c

## Purpose
`exmisc.c` groups AML execution helpers for reference creation and arithmetic/logical operators. It exists to keep opcode execution logic compact and centralized around simple value-oriented helpers.

## Important APIs and data structures
- `acpi_ex_get_object_reference()`
- `acpi_ex_do_math_op()`
- `acpi_ex_do_logical_numeric_op()`
- `acpi_ex_do_logical_op()`
- Uses `union acpi_operand_object`, descriptor-type checks, and AML opcode constants from `amlcode.h`.

## Control flow
`acpi_ex_get_object_reference()` accepts either an existing local-reference operand or a resolved namespace node. For local references it only permits local, arg, or debug reference classes and extracts the referenced pseudo-node/object. For named descriptors it uses the node directly. It then creates a new `ACPI_TYPE_LOCAL_REFERENCE` object with class `ACPI_REFCLASS_REFOF` targeting that resolved object.

`acpi_ex_do_math_op()` is a straight opcode switch for add, subtract, multiply, bitwise operations, and shifts. The shift cases explicitly guard against counts greater than or equal to `acpi_gbl_integer_bit_width` to avoid undefined C behavior.

`acpi_ex_do_logical_numeric_op()` handles only `LAnd` and `LOr`, both on integers, and writes a boolean byte result.

`acpi_ex_do_logical_op()` is the more general comparison helper for `LEqual`, `LGreater`, and `LLess`. It uses operand0’s type to decide how to convert operand1:
- integer => `acpi_ex_convert_to_integer()`,
- string => `acpi_ex_convert_to_string()`,
- buffer => `acpi_ex_convert_to_buffer()`.
Integer comparisons are direct numeric comparisons. String and buffer comparisons use shared length/pointer fields plus `memcmp()` on the shortest prefix, then length-based tie breaking for greater-than or less-than. Any temporary converted operand1 object is dereferenced before return.

## Dependencies
- Conversion helpers from `exconvrt.c`.
- AML opcode definitions from `amlcode.h`.
- ACPICA utility helpers for object type names and debug/error reporting.

## Integration points
- These helpers are called from opcode execution paths elsewhere in the AML interpreter.
- `acpi_ex_get_object_reference()` underpins `RefOf` and `CondRefOf` behavior.
- Comparison and math helpers consume the same operand objects produced by field reads, conversions, and namespace resolution in other executor files.

## Risks
- Comparison semantics are intentionally asymmetric because operand0 drives conversion of operand1.
- Only a subset of reference classes can be re-referenced by `acpi_ex_get_object_reference()`.
- Shift behavior is guarded to avoid C undefined behavior, so AML callers may see explicit zeroing rather than host-dependent results for large shift counts.

## Test/build signals
- Good signals include correct boolean results across integer/string/buffer comparisons, rejection of invalid reference classes, and deterministic results for oversized shifts.

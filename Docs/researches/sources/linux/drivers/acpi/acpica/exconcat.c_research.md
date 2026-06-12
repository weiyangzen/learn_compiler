# Research: sources/linux/drivers/acpi/acpica/exconcat.c

## Purpose
`exconcat.c` implements AML concatenate-style execution helpers. It handles generic `Concatenate` semantics across integers, strings, and buffers, extends concatenation to arbitrary object types by converting them to descriptive strings, and implements resource-template concatenation.

## Important APIs and data structures
- `acpi_ex_do_concatenate()`: generic concatenate helper.
- `acpi_ex_concat_template()`: concatenates two resource templates.
- Internal helper `acpi_ex_convert_to_object_type_string()`.
- Uses `union acpi_operand_object` heavily, especially integer/string/buffer variants.

## Control flow
`acpi_ex_do_concatenate()` first preprocesses both operands. If either operand is not already an integer, string, or buffer, it is converted into a string like `"[Device Object]"` via `acpi_ex_convert_to_object_type_string()`. Then the first operand’s type drives conversion of the second operand:
- integer first operand: second operand is converted with `acpi_ex_convert_to_integer()`,
- buffer first operand: second operand is converted with `acpi_ex_convert_to_buffer()`,
- string first operand: integer/string/buffer second operands are converted with `acpi_ex_convert_to_string()`.

After conversion, the function creates a new result object:
- integer + integer => new buffer containing both integers in little-endian byte order,
- string + string => new string using `strcpy()` + `strcat()`,
- buffer + buffer => new buffer using two `memcpy()` calls.

Reference cleanup is explicit: any temporary conversion object is dereferenced before return.

`acpi_ex_concat_template()` is specialized for AML resource templates. It locates each template’s end-tag descriptor with `acpi_ut_get_resource_end_tag()`, computes the length excluding the original end tag, allocates a combined buffer, copies both payloads, and appends exactly one end tag with checksum zeroed.

## Dependencies
- Conversion helpers from `exconvrt.c`.
- Resource-template helper `acpi_ut_get_resource_end_tag()` and `struct aml_resource_end_tag` from `amlresrc.h`.
- Internal object constructors `acpi_ut_create_buffer_object()` and `acpi_ut_create_string_object()`.

## Integration points
- Called from AML execution paths that implement `Concatenate` and resource-template operations.
- Depends on the conversion layer to enforce ACPICA’s implicit-conversion behavior.
- The object-type-string extension is particularly useful for ACPICA’s `Printf`/`Fprintf` support, as called out in the source comments.

## Risks
- Result type depends on operand0, so behavior is asymmetric by design.
- The file intentionally extends spec behavior by accepting non-standard object types and converting them to strings; callers expecting strict spec rejection will not get it here.
- String and buffer sizing must exactly match concatenated lengths; correctness relies on the internal object constructors returning zero-terminated or properly sized buffers.

## Test/build signals
- Useful runtime signals are correct little-endian integer-buffer concatenation, single-end-tag output for resource-template concatenation, and no leaked temporary conversion objects when mixed operand types are used.

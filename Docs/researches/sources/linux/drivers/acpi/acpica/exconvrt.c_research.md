# Research: sources/linux/drivers/acpi/acpica/exconvrt.c

## Purpose
`exconvrt.c` centralizes ACPICA object conversions. It converts among integer, buffer, and string operand types and applies AML store-time implicit conversion rules based on the destination operand category.

## Important APIs and data structures
- `acpi_ex_convert_to_integer()`
- `acpi_ex_convert_to_buffer()`
- `acpi_ex_convert_to_string()`
- `acpi_ex_convert_to_target_type()`
- Internal helper `acpi_ex_convert_to_ascii()`
- Important globals/macros: `acpi_gbl_integer_byte_width`, `acpi_gbl_integer_bit_width`, `GET_CURRENT_ARG_TYPE(...)`, `ACPI_IMPLICIT_CONVERSION`, `ACPI_EXPLICIT_CONVERT_DECIMAL`, `ACPI_EXPLICIT_CONVERT_HEX`.

## Control flow
`acpi_ex_convert_to_integer()` accepts integers unchanged, treats buffers and strings through their common pointer/length fields, and diverges by source type:
- strings are parsed by `acpi_ut_implicit_strtoul64()` or `acpi_ut_explicit_strtoul64()` depending on the conversion mode,
- buffers are packed little-endian into a `u64`, capped at the current integer width.
It then creates a new integer object and truncates it for 32-bit tables if needed.

`acpi_ex_convert_to_buffer()` accepts buffers unchanged, converts integers into fixed-width little-endian byte arrays, and converts strings into buffers sized `length + 1` so the terminating null survives.

`acpi_ex_convert_to_string()` supports both explicit and implicit policies. Integer conversion chooses decimal or hex formatting and optionally prepends `0x`. Buffer conversion can emit comma-separated decimal bytes, space-separated implicit hex bytes, or comma-separated explicit hex bytes, again using `0x` prefixes for hex formatting. Formatting is delegated to `acpi_ex_convert_to_ascii()`, which suppresses or preserves leading zeros depending on the mode.

`acpi_ex_convert_to_target_type()` decides whether conversion is legal based on the current AML operand-role metadata from `walk_state->op_info->runtime_args`. Explicit targets mostly reject type changes except for region fields, while store targets may coerce integers, strings, or buffers to the destination type. A raw `AE_TYPE` from conversion is deliberately normalized to success so the store layer can overwrite the target with the source object when AML rules permit.

## Dependencies
- String parsing and formatting helpers in the ACPICA utility layer.
- Interpreter metadata from `acinterp.h`.
- Table-width truncation helper `acpi_ex_truncate_for32bit_table()`.

## Integration points
- `exconcat.c` and `exmisc.c` rely on these conversions for operand harmonization.
- Field and store execution paths use `acpi_ex_convert_to_target_type()` to implement AML implicit store semantics.
- Formatting conventions here affect visible behavior of `ToString`, `ToHexString`, `ToDecimalString`, and implicit comparisons.

## Risks
- String-to-integer behavior intentionally differs between implicit and explicit conversions.
- Buffer-to-string conversion format varies by conversion mode and includes `0x` prefixes for hex paths, which is observable API behavior.
- `acpi_ex_convert_to_target_type()` silently downgrades `AE_TYPE` to success to support overwrite semantics; callers must understand that failed coercion does not always abort the store.

## Test/build signals
- Strong signals include correct little-endian buffer packing, explicit-vs-implicit string parse differences, correct hex/decimal formatting, and store-time conversions matching destination type expectations from AML runtime argument classes.

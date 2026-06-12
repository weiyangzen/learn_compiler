# Research: sources/linux/drivers/acpi/acpica/uthex.c

## Purpose
Provides small utility conversions between hexadecimal numeric values and ASCII hex representations.

## Important APIs/data structures
- `acpi_ut_hex_to_ascii_char(integer, position)` extracts one nibble and maps it through `acpi_gbl_hex_to_ascii`.
- `acpi_ut_ascii_to_hex_byte(two_ascii_chars, return_byte)` converts exactly two ASCII hex digits into one byte.
- `acpi_ut_ascii_char_to_hex(hex_char)` converts one ASCII hex digit into its numeric nibble.
- Static table: `acpi_gbl_hex_to_ascii[]`.

## Control flow
The file is intentionally minimal. `acpi_ut_hex_to_ascii_char()` shifts the requested nibble into place and indexes the lookup table. `acpi_ut_ascii_to_hex_byte()` validates both characters with `isxdigit`, then combines high and low nibbles via `acpi_ut_ascii_char_to_hex()`. The character-to-hex helper chooses among `'0'..'9'`, `'A'..'F'`, and lowercase `'a'..'f'` through ordered comparisons.

## Dependencies
- Bit helper `acpi_ut_short_shift_right()`.
- Standard character classification through `isxdigit`.
- ACPICA status codes such as `AE_BAD_HEX_CONSTANT`.

## Integration points
Used anywhere ACPICA tools or compiler-side helpers need to format or parse short hexadecimal fragments, especially outside the runtime table manager.

## Risks
- `acpi_ut_ascii_char_to_hex()` assumes the caller already validated the character class.
- The file is component-tagged `ACPI_COMPILER`, reflecting its stronger utility/tooling orientation than runtime-kernel logic.

## Test/build signals
- Straightforward unit targets: upper/lowercase digits, invalid characters, and nibble extraction at several bit positions.

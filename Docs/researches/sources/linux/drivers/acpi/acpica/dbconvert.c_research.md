# Research: sources/linux/drivers/acpi/acpica/dbconvert.c

## Purpose
`dbconvert.c` implements debugger-side literal conversion routines. It turns command-line tokens into typed `union acpi_object` instances, supports nested package parsing, and provides encode/decode helpers for `_PLD` buffers.

## Important APIs/Data Structures
- `acpi_db_hex_char_to_value` converts a single ASCII hex digit to a nibble and returns `AE_BAD_HEX_CONSTANT` on invalid input.
- Internal helper `acpi_db_hex_byte_to_binary` converts two hex digits into one byte.
- Internal helper `acpi_db_convert_to_buffer` parses a comma/space separated hex-byte list into a heap-allocated ACPI buffer object.
- `acpi_db_convert_to_package` recursively tokenizes bracketed package syntax and fills a dynamically allocated `union acpi_object` element array.
- `acpi_db_convert_to_object` is the main dispatch function that chooses string, buffer, package, or integer conversion based on parser-assigned token type.
- `_PLD` helpers `acpi_db_encode_pld_buffer` and `acpi_db_dump_pld_buffer` convert between `struct acpi_pld_info` and the buffer encoding expected by ACPICA firmware interfaces.
- `DB_DEFAULT_PKG_ELEMENTS` bounds the default package element array size for debugger-created package objects.

## Control Flow
- Tokenization is delegated to `acpi_db_get_next_token` from `dbinput.c`; this file handles typed conversion after token boundaries are known.
- Buffer conversion strips leading whitespace, computes output length in a first pass, allocates storage, then performs a second pass that converts each byte.
- Package conversion loops over tokens until exhaustion or element-limit hit, recursively invoking `acpi_db_convert_to_object` for nested content.
- On any package-element conversion failure, the code uses `acpi_db_delete_objects` to recursively free partially constructed objects before returning the error.
- Integer conversion falls through to `acpi_ut_strtoul64`, making unquoted/unbracketed/unparenthesized tokens default to integer semantics.

## Dependencies
- Includes `accommon.h` and `acdebug.h`.
- Depends on tokenizer support in `dbinput.c`, object cleanup in `dbexec.c`, and numeric/string helpers from the ACPICA utility layer.
- `_PLD` support relies on ACPICA platform-layout definitions and allocation macros.

## Integration Points
- `dbexec.c` uses `acpi_db_convert_to_object` when turning command-line method arguments into the `union acpi_object` array passed to `acpi_evaluate_object`.
- Debugger command parsing in `dbinput.c` sets the token types that drive this module.
- `_PLD` display in `dbexec.c` uses `acpi_db_dump_pld_buffer` when a traced/evaluated object is a `_PLD` result.

## Risks
- Package construction is bounded by a fixed default capacity of 33 elements; oversized debugger package literals may silently truncate once the loop limit is hit.
- The conversion layer owns heap allocations for buffers and packages, so every caller must use the matching recursive cleanup path.
- Buffer parsing assumes an even two-hex-digit encoding for bytes; malformed tokens fail late during conversion rather than at tokenization time.

## Test/Build Signals
- Error paths return ACPICA statuses such as `AE_BAD_HEX_CONSTANT` and `AE_NO_MEMORY`, so debugger argument parsing is a direct runtime signal for these conversions.
- The recursive cleanup pattern with `acpi_db_delete_objects` is a strong behavioral invariant that should be exercised by malformed nested package input.
- `_PLD` encode/decode helpers imply a specialized test surface around physical-location descriptor round trips.

# Research: sources/linux/drivers/acpi/acpica/utuuid.c

## Purpose
This file provides ACPICA utility conversions between textual UUID strings and their 16-byte binary representation. It exists primarily for compiler, exec, and help-style builds that need to handle ACPI UUID encodings.

## Important APIs/Data Structures
The core data structure is the static mapping table `acpi_gbl_map_to_uuid_offset[]`, which translates UUID byte positions to string offsets in the canonical 36-character format. The two APIs are `acpi_ut_convert_string_to_uuid()` and `acpi_ut_convert_uuid_to_string()`.

## Control Flow
String-to-buffer conversion iterates over the 16 UUID bytes, reads the two mapped hex digits for each byte from the formatted string, and packs them into one output byte. The reverse conversion iterates over the binary bytes, emits two hex characters into the mapped string positions, then explicitly writes hyphens at the four fixed separator offsets and a trailing null terminator.

## Dependencies
This file depends on ACPICA hex conversion helpers and UUID-related constants such as `UUID_BUFFER_LENGTH`, `UUID_STRING_LENGTH`, and the hyphen offsets. It is compiled only for ACPICA compiler/help/exec style environments.

## Integration Points
These routines support ACPI constructs such as `to_UUID` handling and any toolchain feature that needs to convert between AML/ASL UUID representations and human-readable strings. By centralizing the byte-order mapping, the file keeps all UUID conversions consistent with the ACPI-defined layout.

## Risks
The mapping table is the critical correctness point because ACPI UUID byte ordering is not the same as a naive left-to-right string copy. Null-parameter checking only exists on the UUID-to-string path, so callers of the string-to-buffer conversion must supply valid pointers.

## Test/Build Signals
Conditional compilation is the primary build signal. Good tests include round-tripping a known UUID through both conversion functions, verifying correct hyphen placement, and confirming that the ACPI-specified byte-order mapping matches expected binary output.

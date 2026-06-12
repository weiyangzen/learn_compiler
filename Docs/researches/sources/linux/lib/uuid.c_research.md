# Research: sources/linux/lib/uuid.c

## Purpose
This file implements UUID/GUID generation, validation, parsing, null constants, and byte-order mapping.

## Important APIs/Data Structures
Exported constants include `guid_null`, `uuid_null`, `guid_index`, and `uuid_index`. Exported functions include `generate_random_uuid()`, `generate_random_guid()`, `guid_gen()`, `uuid_gen()`, `uuid_is_valid()`, `guid_parse()`, and `uuid_parse()`. `guid_index` maps canonical text into little-endian GUID field order, while `uuid_index` preserves canonical byte order.

## Control Flow
Random generation fills 16 bytes, sets DCE variant bits, and sets version 4 in the byte position appropriate to GUID or UUID layout. `uuid_is_valid()` checks the canonical 36-character hyphenated format. `__uuid_parse()` validates the string, converts paired hex digits using a static source-index table, and writes bytes through the requested endian index mapping. Public parse wrappers pass GUID or UUID destination arrays and index tables.

## Dependencies
The file depends on random bytes, ctype/hex helpers, errno values, UUID type definitions, and export infrastructure.

## Integration Points
Kernel callers use these helpers for boot IDs, filesystem identifiers, firmware GUIDs, and parsing canonical UUID text. `uuid_kunit.c` directly validates parse behavior.

## Risks
Version bit positions differ between GUID and UUID byte layouts. `uuid_is_valid()` assumes the input points to at least `UUID_STRING_LEN` readable characters. Parsing canonical text into the wrong index table silently changes byte order.

## Test/Build Signals
Build success exports UUID/GUID helpers. Runtime signals include valid version/variant bits in generated identifiers, correct rejection of malformed strings, and KUnit parse tests matching expected byte arrays.

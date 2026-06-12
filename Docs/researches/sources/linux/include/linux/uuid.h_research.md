# Research: sources/linux/include/linux/uuid.h

## Purpose
Defines Linux GUID and UUID types plus helpers for initialization, comparison, copying, import/export, random generation, validation, and string parsing. It standardizes byte-order handling for GUID versus UUID layouts.

## Important APIs/Data Structures
Key types are `guid_t` and `uuid_t`, both wrapping 16-byte arrays. Macros include `GUID_INIT`, `UUID_INIT`, `UUID_SIZE`, and `UUID_STRING_LEN`. Functions include `guid_gen`, `uuid_gen`, `generate_random_guid`, `generate_random_uuid`, `uuid_is_valid`, `guid_parse`, and `uuid_parse`; inline helpers compare, copy, import, export, and test null values.

## Control Flow
Callers initialize constants with layout-aware macros, parse strings into typed values, compare or copy values inline, and export/import byte arrays when crossing firmware, filesystem, or userspace boundaries. Random generators fill a 16-byte value and apply UUID/GUID conventions in implementation code.

## Dependencies
Includes `linux/string.h` and uses kernel integer types. It depends on random and parser implementations elsewhere for non-inline functions.

## Integration Points
Used across EFI, device identifiers, VFIO tokens, dma-buf UUIDs, filesystem metadata, and any subsystem needing canonical 128-bit identifiers.

## Risks
GUID and UUID byte order differ; using the wrong type or initializer can silently produce mismatched identifiers. String validation must precede parsing for user input. Null UUID/GUID checks are simple byte comparisons and do not imply object existence.

## Test/Build Signals
Build signals are broad subsystem compilation. Runtime/unit tests should cover parse/format round trips, null detection, GUID versus UUID byte order, random generation uniqueness expectations, and user-input validation.

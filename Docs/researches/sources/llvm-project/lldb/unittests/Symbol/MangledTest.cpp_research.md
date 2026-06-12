# Research: sources/llvm-project/lldb/unittests/Symbol/MangledTest.cpp

## Purpose
This file tests binary encode/decode round trips for `Mangled` names.

## Important APIs/Data Structures
The helper uses `Mangled`, `DataEncoder`, `DataExtractor`, `ConstStringTable`, `StringTableReader`, byte order values, and eight-byte address size.

## Control Flow
`EncodeDecode` serializes a `Mangled` object and its string table, decodes the string table, decodes a new `Mangled`, and compares equality. The test runs the helper for little and big endian encodings across empty names, mangled-only names, demangled-only names, and deliberately mismatched mangled/demangled strings.

## Dependencies
Dependencies include `lldb/Core/Mangled.h`, data-file cache string table utilities, data encoder/extractor utilities, and GoogleTest.

## Integration Points
`Mangled` serialization is used by LLDB cached debug data paths where names must survive endian-independent persistence.

## Risks
The computed-demangled case is present but its encode/decode assertion is commented out, leaving that state undercovered. The test does not cover corrupted data or string table decode failures.

## Test/Build Signals
Passing tests signal that persisted `Mangled` objects round-trip for the covered name states and endian modes.

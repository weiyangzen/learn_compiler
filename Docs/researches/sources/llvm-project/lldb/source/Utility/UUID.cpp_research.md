# Research: sources/llvm-project/lldb/source/Utility/UUID.cpp

## Purpose
Implements UUID construction, formatting, parsing, dumping, and random generation. It supports standard 16-byte UUID formatting and longer byte sequences with additional separators.

## Important APIs/Data Structures
Important methods include the PDB70 CodeView record constructor, `GetAsString`, `Dump`, `DecodeUUIDBytesFromString`, `SetFromStringRef`, and `Generate`. Helper functions decide separator positions and convert hex digits.

## Control Flow
PDB70 construction byte-swaps CodeView fields before storing either the full debug-info record or UUID-only bytes depending on age. Formatting iterates bytes, inserts separators, and prints lowercase zero-padded hex. Parsing trims leading whitespace, decodes hex pairs while skipping dashes, and requires full consumption plus at least one byte.

## Dependencies
Uses `Stream`, LLVM `StringRef`, formatting, random byte generation, byte swapping, chrono, and standard random fallback.

## Integration Points
Object-file, symbol, module, and debug-info code can use UUIDs for identity and matching. `Dump` integrates with LLDB streams.

## Risks
Random generation falls back to time-seeded default random engine if secure random bytes fail. Parsing accepts arbitrary byte counts, not just canonical UUID length. PDB byte swapping mutates a local copy before storage.

## Test/Build Signals
Tests should cover canonical formatting, custom separators, dashed and undashed parse, invalid trailing characters, whitespace handling, empty parse rejection, PDB70 age/no-age behavior, and generation length.

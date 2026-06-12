# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/SerializationTests.cpp

## Purpose

This file tests clangd index serialization and deserialization for YAML and RIFF/binary formats. It verifies symbols, references, relations, compile commands, include graph sources, compression/string tables, and robustness against malformed binary payloads that could otherwise trigger huge allocations or crashes.

## Important APIs/Data Structures

- `readIndexFile` parses serialized index data into `IndexFileIn`.
- `IndexFileOut` serializes index data, with `IndexFileFormat::RIFF` used for binary conversion tests.
- `SymbolSlab`, `RefSlab`, `RelationSlab`, `IncludeGraph`, `IncludeGraphNode`, and `tooling::CompileCommand` are the payload structures under test.
- Matchers `id`, `qName`, and `IncludeHeaderWithRefAndDirectives` validate deserialized symbol identity and include-header metadata.
- Helpers `yamlFromSymbols`, `yamlFromRefs`, and `yamlFromRelations` compare round-tripped binary output through YAML text.
- `ScopedMemoryLimit` limits address-space usage on supported Unix platforms during malicious-input tests.

## Control Flow

The file defines a representative YAML index with two symbols, refs, relations, a compile command, and source/include graph data. `YAMLConversions` parses it and validates all major fields. `BinaryConversions` serializes the parsed index to RIFF and parses it back, comparing YAML forms of slabs for stable round-trip behavior.

`SrcsTest` and `CmdlTest` replace source graph and compile-command payloads before binary serialization and verify that the supported fields survive while unsupported compile-command fields are intentionally not preserved. The malformed-input tests serialize a valid file, parse its RIFF chunks, corrupt either the `srcs` direct-include count or the compressed string-table size, then verify that parsing fails cleanly instead of allocating excessive memory.

## Dependencies

The file depends on clangd `index/Serialization.h`, `RIFF.h`, `Headers.h`, `support/Logger.h`, Clang compilation database types, LLVM string/compression/error utilities, and platform `rlimit` support where available. gtest/gmock provides structured assertions.

## Integration Points

The suite connects clangd's on-disk index format to symbol/index data structures, include graph persistence, compile command persistence, RIFF chunk parsing, varint decoding, compression, and defensive deserialization logic. It is important for background index storage and static index loading.

## Risks

- Binary corruption tests depend on RIFF chunk identifiers and internal layout details such as `srcs`, `stri`, digest placement, and varint encoding.
- Memory-limit behavior is platform- and sanitizer-dependent, so the guard class is conditional.
- Round-trip comparisons through YAML are useful for readable diffs but may hide binary-format changes that preserve logical YAML output.
- The compile command test intentionally checks that some fields are not serialized; future format extensions must update expectations deliberately.

## Test/Build Signals

Passing tests signal that clangd can parse old-style YAML, round-trip index data through RIFF, preserve source/include graph metadata, serialize supported compile-command fields, and reject malformed binary sizes safely. Failures usually identify serialization schema drift, RIFF parser changes, compression availability assumptions, or insufficient input validation.

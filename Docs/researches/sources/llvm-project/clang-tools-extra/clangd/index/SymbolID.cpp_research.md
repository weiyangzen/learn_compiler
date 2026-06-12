# Research: sources/llvm-project/clang-tools-extra/clangd/index/SymbolID.cpp

## Purpose
This file implements construction, raw/hex conversion, parsing, and printing for `SymbolID`.

## Important APIs/Data Structures
`SymbolID::SymbolID(StringRef USR)` hashes a USR with SHA1 and truncates it to eight bytes. `raw()`, `fromRaw()`, `str()`, `fromStr()`, and `operator<<` expose binary and hex forms.

## Control Flow
Constructing from a USR computes SHA1 and copies the first `RawSize` bytes. `fromRaw()` asserts exact raw size and copies bytes. `fromStr()` validates hex length and characters before decoding to raw bytes.

## Dependencies
It depends on `SymbolID.h`, clangd logging/error helpers through `support/Logger.h`, LLVM string extras, and LLVM SHA1.

## Integration Points
`SymbolCollector` obtains IDs for declarations and macros. `SymbolID` keys maps in slabs, indexes, refs, relations, serialization, and query requests.

## Risks
The eight-byte truncated hash trades memory for collision risk. All serialized and textual forms assume `RawSize` is stable; changing it would affect index format and compatibility.

## Test/Build Signals
Tests should cover stable hashing, raw round-trip, hex round-trip, invalid length/hex diagnostics, null ID behavior, ordering, and stream output.

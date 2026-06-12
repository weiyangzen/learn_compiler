# Research: sources/llvm-project/clang-tools-extra/clangd/index/SymbolID.h

## Purpose
This header defines `SymbolID`, clangd's compact key for C/C++ symbols in indexes.

## Important APIs/Data Structures
`SymbolID` stores an eight-byte truncated SHA1 hash of a USR. It supports equality, ordering, raw binary access, raw construction, hex conversion/parsing, null checks, hashing, stream output, and LLVM `DenseMapInfo`.

## Control Flow
Collectors create IDs from USRs or macro identity. Indexes use IDs as stable keys for symbols, references, relations, and requests.

## Dependencies
It depends on LLVM hashing, `StringRef`, error handling, raw streams, arrays, and fixed-width integer types.

## Integration Points
Every index data structure in this group uses `SymbolID`: `Symbol`, `Ref`, `Relation`, slabs, query requests, serialization, and in-memory maps.

## Risks
DenseMap empty and tombstone keys are real hashed USR strings; they must not collide with normal keys in practice. Ordering uses bit-cast integer comparison, not lexicographic ordering.

## Test/Build Signals
Tests should verify DenseMap usability, hash stability, raw size assumptions, null behavior, and compatibility with serialization encoding.

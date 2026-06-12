# Research: sources/llvm-project/clang-tools-extra/clangd/index/SymbolLocation.h

## Purpose
This header defines the compact source-location representation used by indexed symbols and references.

## Important APIs/Data Structures
`SymbolLocation::Position` packs line and column into a 32-bit integer with 20 line bits and 12 column bits. `SymbolLocation` stores half-open start/end positions and a null-terminated file URI pointer. Comparisons and stream output are declared here.

## Control Flow
Indexing code fills positions from source locations. Query and serialization code compare, sort, print, and encode them without reopening source files.

## Dependencies
It depends on LLVM `StringRef`, raw streams, fixed-width integer types, and C string comparison through inline operators.

## Integration Points
`Symbol`, `Ref`, `Merge`, `Serialization`, and `SymbolCollector` all rely on this location model. It bridges Clang source locations to LSP-compatible line/column responses.

## Risks
`FileURI` is a raw pointer and must reference null-terminated storage. The column definition can be UTF-16 or UTF-8 depending on negotiated protocol encoding, so producers and consumers must agree.

## Test/Build Signals
Tests should verify ordering/equality, overflow detection, null/empty location behavior, and serialization round-trips.

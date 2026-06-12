# Research: sources/llvm-project/clang-tools-extra/clang-include-fixer/find-all-symbols/HeaderMapCollector.cpp

## Purpose
Implements exact and regex-based header remapping for symbol collection.

## Important APIs/Data Structures
Defines `HeaderMapCollector` construction from a `RegexHeaderMap` and `getMappedHeader`. It stores exact string mappings and compiled `llvm::Regex` entries with mapped header string pointers.

## Control Flow
The constructor compiles regex entries into the mutable table. `getMappedHeader` first checks exact mappings, then scans regex mappings and returns the first match, otherwise returning the original header.

## Dependencies
Depends on `HeaderMapCollector.h` and LLVM `Regex`.

## Integration Points
Used by `PathConfig` and symbol/macro creation to canonicalize which header include-fixer should suggest. `PragmaCommentHandler` can add exact mappings during preprocessing.

## Risks
Regex mapped header strings are non-owned `const char*`, so their backing table must outlive the collector. The code asserts regex validity only in debug builds. First regex match wins, making ordering significant.

## Test/Build Signals
Tests should cover exact override precedence, regex matching, no-match passthrough, invalid regex behavior in debug builds, and lifetime assumptions for static mapping tables.

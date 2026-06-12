# Research: sources/llvm-project/clang-tools-extra/clang-include-fixer/find-all-symbols/STLPostfixHeaderMap.h

## Purpose
The header declares access to the standard-library postfix header mapping used during symbol indexing.

## Important APIs and Data Structures
The exported API is `const HeaderMapCollector::RegexHeaderMap *getSTLPostfixHeaderMap();`. The return type exposes a shared, read-only regex map owned internally by the implementation.

## Control Flow
The header has no runtime flow. It communicates that callers should obtain, not own, the table.

## Dependencies
It includes `HeaderMapCollector.h` for the `RegexHeaderMap` alias and lives under `clang::find_all_symbols`.

## Integration Points
The find-all-symbols tool passes this table into the action factory. Header map collection can combine these static postfix rules with pragma-derived mappings.

## Risks
The raw pointer API assumes static lifetime and read-only use. Any future mutable or generated mapping would need to preserve compatibility or change ownership semantics.

## Test/Build Signals
Build coverage comes from users linking against the find-all-symbols library. A minimal test should assert that the pointer is non-null and contains expected mappings through the collector behavior.

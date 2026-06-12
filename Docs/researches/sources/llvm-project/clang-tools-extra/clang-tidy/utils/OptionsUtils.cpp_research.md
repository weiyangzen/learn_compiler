# Research: sources/llvm-project/clang-tools-extra/clang-tidy/utils/OptionsUtils.cpp

## Purpose
`OptionsUtils.cpp` implements small helpers for parsing and serializing semicolon-separated clang-tidy option lists.

## Important APIs/data structures
- `parseStringList()` trims whitespace and leading/trailing semicolons, splits on `;`, and omits empty entries.
- `parseListPair()` merges two semicolon-separated lists while treating an empty side as absent.
- `serializeStringList()` joins strings with `;`.
- `StringsDelimiter` is the single delimiter constant.

## Control flow
Parsing repeatedly splits the remaining `StringRef`, trims each item, and pushes only non-empty entries. `parseListPair()` normalizes each side and either delegates to `parseStringList()` or appends both lists in order.

## Dependencies
The file depends on `OptionsUtils.h`, LLVM `StringRef`, `ArrayRef`, and `llvm::join`.

## Integration points
Clang-tidy checks use these helpers for options that need stable string-list storage in `.clang-tidy` configuration.

## Risks
Returned `StringRef`s reference the original option storage; callers must not outlive that string buffer unless they copy values. The format does not escape delimiters, so entries cannot contain semicolons.

## Test/build signals
Tests should cover empty strings, whitespace, repeated delimiters, pair merging, trailing separators, and serialization round trips for simple entries.

# Research: sources/llvm-project/clang-tools-extra/clang-tidy/utils/OptionsUtils.h

## Purpose
`OptionsUtils.h` declares helpers for clang-tidy options represented as semicolon-separated string lists.

## Important APIs/data structures
- `parseStringList(StringRef)` returns non-empty trimmed list entries.
- `parseListPair(StringRef, StringRef)` merges two option strings.
- `serializeStringList(ArrayRef<StringRef>)` emits a parseable option string.

## Control flow
The header provides declarations only. The implementation performs delimiter-based splitting and joining.

## Dependencies
It depends on Clang's LLVM type aliases plus C++ string/vector.

## Integration points
Checks include this header when they expose list-like options and want consistent parsing with other clang-tidy utilities.

## Risks
The API returns `StringRef` values tied to input storage and does not support escaping delimiters.

## Test/build signals
Build coverage validates declarations. Unit tests should target `OptionsUtils.cpp` parsing behavior.

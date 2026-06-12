# Research: sources/llvm-project/lld/Common/Utils.cpp

## Purpose
This file currently provides a shared symbol-name normalization helper. It extracts a root symbol name from compiler-generated suffix forms.

## Important APIs/Data Structures
`lld::utils::getRootSymbol` takes a `StringRef`, removes a trailing `.Tgm`, splits off a final `.llvm.` suffix component, then splits off a final `.__uniq.` suffix component and returns the remaining prefix.

## Control Flow
Callers pass a symbol name that may include generated uniqueness or LLVM suffixes. The helper applies suffix trimming in a fixed order and returns a `StringRef` into the original name storage.

## Dependencies
The file depends on `lld/Common/Utils.h` and LLVM/lld namespace aliases.

## Integration Points
Any lld port can use this helper when grouping or diagnosing symbols that have compiler-generated suffixes. The result is useful for mapping back to a user-visible root symbol.

## Risks
The operation is purely syntactic and may trim names that intentionally contain these marker substrings. Returned storage aliases the input string, so callers must preserve input lifetime.

## Test/Build Signals
Tests should cover names with `.Tgm`, `.llvm.`, `.__uniq.`, combinations of suffixes, and names without generated markers. Build signals are limited to declaration compatibility.

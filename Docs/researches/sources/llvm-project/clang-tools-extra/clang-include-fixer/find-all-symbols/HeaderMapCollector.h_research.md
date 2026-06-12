# Research: sources/llvm-project/clang-tools-extra/clang-include-fixer/find-all-symbols/HeaderMapCollector.h

## Purpose
Declares a header remapping helper that maps physical declaration headers to preferred include headers.

## Important APIs/Data Structures
`HeaderMapCollector` defines `HeaderMap`, `RegexHeaderMap`, `addHeaderMapping`, and `getMappedHeader`. It owns exact string mappings and mutable compiled regex mappings.

## Control Flow
Clients construct it with optional regex mappings, add discovered exact mappings, and ask for mapped headers during symbol creation.

## Dependencies
Depends on LLVM `StringMap`, `Regex`, and STL strings/vectors.

## Integration Points
Used by find-all-symbols AST/macro collectors and pragma comment handler. Its mapped output becomes `SymbolInfo` file paths used by include-fixer suggestions.

## Risks
The file banner has a typo in the filename comment, but behavior is unaffected. Regex mapping values are non-owned, and mutable regex storage means logically const lookup may still touch mutable state.

## Test/Build Signals
Header compile signal is use in find-all-symbols action. Tests should validate exact and regex remapping through `getMappedHeader`.

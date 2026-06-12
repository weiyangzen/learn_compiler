# Research: sources/llvm-project/clang-tools-extra/clang-include-fixer/IncludeFixerContext.cpp

## Purpose
Builds a normalized include-fixer context by deduplicating query sites and turning matched symbol candidates into header plus qualified-name replacement information.

## Important APIs/Data Structures
Important helpers are `SplitQualifiers` and `createQualifiedNameForReplacement`. The constructor fills `HeaderInfos` from `QuerySymbolInfos` and matched `SymbolInfo` values.

## Control Flow
The constructor sorts query symbols by replacement range, removes duplicate ranges, then for each matched symbol computes a replacement qualified name. It accounts for stripped nested qualifiers, removes qualifiers already present in the current scope, and deduplicates identical header/qualified-name pairs.

## Dependencies
Depends on `IncludeFixerContext.h`, LLVM STL extras, `tooling::Range`, and `find_all_symbols::SymbolInfo`.

## Integration Points
`IncludeFixerSemaSource::getIncludeFixerContext` constructs this object after minimizing include paths. `createIncludeFixerReplacements` later reads `HeaderInfos` and `QuerySymbolInfos`.

## Risks
Header info deduplication only removes consecutive duplicates because no sort is done immediately before `unique`; it relies on candidate order grouping identical entries. `getSymbolIdentifier` and `getSymbolRange` assume at least one query symbol. Qualified-name reconstruction is string-based and sensitive to nested class/namespace formatting.

## Test/Build Signals
Tests should cover duplicate ranges, global `::` names, common scope prefix removal, nested class stripped qualifiers, and duplicate header candidates. Build signal is inclusion in `clangIncludeFixer`.

# Research: sources/llvm-project/clang-tools-extra/include-cleaner/include/clang-include-cleaner/IncludeSpeller.h

## Purpose
Declares an extension point for converting `Header` providers into concrete `#include` spellings.

## Important APIs/data structures
Defines abstract class `IncludeSpeller`, nested `Input`, registry alias `IncludeSpellingStrategy`, and function `spellHeader`.

## Control flow
Clients can register custom spelling strategies. `spellHeader` later queries strategies and falls back to default header-search based spelling.

## Dependencies
Depends on `Types.h`, clang `HeaderSearch`, and LLVM `Registry`.

## Integration points
Used by analysis and HTML reporting when suggesting missing includes.

## Risks
Custom registry behavior is process-global and order-sensitive. Returned strings must include quotes or angle brackets and be directly includeable.

## Test/build signals
Compilation validates API availability; missing-include tests indirectly verify default spelling behavior.

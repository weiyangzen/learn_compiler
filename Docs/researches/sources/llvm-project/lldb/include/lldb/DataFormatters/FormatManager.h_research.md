# Research: sources/llvm-project/lldb/include/lldb/DataFormatters/FormatManager.h

## Purpose
Implements LLDB's low-level data formatter registry, category manager, cache, and lookup engine.

## Important APIs/Data Structures
`FormatManager` implements `IFormatChangeListener`. It owns named summaries, a `TypeCategoryMap`, per-language `LanguageCategory` objects, a `FormatCache`, revision counter, and default/system/vector category names. APIs manage categories, retrieve type-specific format/summary/filter/synthetic entries, look up formatter implementations for `ValueObject`, map format strings/chars, and compute possible match candidates.

## Control Flow
Formatter changes call `Changed`, increasing the revision. Lookup builds `FormattersMatchData`, checks cache/hardcoded finders/categories/language categories, and returns the first valid formatter according to category order and match flags.

## Dependencies
Uses `FormatCache`, `FormatClasses`, `FormattersContainer`, `LanguageCategory`, `TypeCategory`, `TypeCategoryMap`, `ValueObject`, `CompilerType`, atomics, mutexes, maps, and LLDB format enums.

## Integration Points
`DataVisualization`, value printing, formatter commands, and language plugins route formatter operations through this manager.

## Risks
Lookup ordering is user-visible. Cache revision, category enable state, and language-category locks must remain consistent under concurrent formatter changes.

## Test/Build Signals
Tests should cover category priority, hardcoded versus user formatter precedence, cache invalidation, format string parsing, vector item formats, and one-line printing decisions.

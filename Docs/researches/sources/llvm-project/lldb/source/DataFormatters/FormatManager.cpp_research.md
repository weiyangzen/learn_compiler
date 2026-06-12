# Research: sources/llvm-project/lldb/source/DataFormatters/FormatManager.cpp

## Purpose

`FormatManager.cpp` is LLDB's central data-formatter registry and lookup engine. It maps format names/chars, manages category enablement and language categories, builds formatter match candidates for value types, resolves formats/summaries/synthetics through caches and categories, and installs built-in system and vector formatters.

## Important APIs and Data Structures

- `FormatInfo g_format_infos[]` maps `lldb::Format` values to command characters and names.
- `FormatManager` owns revision state, a global `FormatCache`, language-category map and mutex, named summaries, category map, and category names for default/system/vector types.
- Lookup APIs include `GetFormat()`, `GetSummaryFormat()`, `GetSyntheticChildren()`, `GetFormatForType()`, `GetSummaryForType()`, `GetFilterForType()`, and `GetSyntheticForType()`.
- Matching APIs include `GetPossibleMatches()`, `GetTypeForCache()`, and `GetCandidateLanguages()`.
- Category APIs include enable/disable all, `ForEachCategory()`, `GetCategory()`, and `GetCategoryForLanguage()`.

## Control Flow

Format-string parsing first tries single-character formats, then exact or prefix-insensitive format names. `Changed()` increments the revision and clears the global and language-specific caches. `GetPossibleMatches()` recursively builds candidate type names from the formatter-normalized compiler type: bitfield type, display type, reference-stripped variants, pointer-stripped variants, array element typedef stripping, language-plugin candidates, typedef-stripped variants, fully unqualified root type, and static type fallback for dynamic values.

General lookup uses `FormattersMatchData`. `GetCached()` checks the global cache, falls back to enabled categories, and stores cacheable results. If no category result is found, `Get()` gives enabled language categories a chance and finally asks hardcoded language providers. Direct `Get*ForType()` APIs scan enabled categories and choose the match with the best enabled position. Construction loads system string/OSType formatters, loads vector summaries, and enables vector/system categories.

## Dependencies

The file depends on `Debugger`, `FormattersHelpers`, `LanguageCategory`, `ScriptInterpreter`, `ExecutionContext`, `Language` plugins, `ValueObject`, `CompilerType`, `TypeCategoryMap`, type summary/format/synthetic classes, LLDB logging, and LLVM STL helpers.

## Integration Points

`DataVisualization` exposes this manager globally. Value-object printing asks it for formats, summaries, and synthetics. User `type` commands mutate categories and trigger `Changed()`. Language plugins provide formatter categories, hardcoded formatters, and custom match candidates.

## Risks

Formatter matching is intentionally broad; changes to candidate generation can affect many language-specific summaries. Cache invalidation must happen on every formatter/category mutation or stale negative/positive results persist. Category priority depends on enabled position, so enable order is observable. `GetCandidateLanguages()` maps C/C++ families to C++ and Objective-C candidates, which can affect cross-language formatter selection. Recursive candidate generation must avoid excessive duplication or cost.

## Test/Build Signals

Build signals include DataFormatters and language plugins compiling. Runtime signals include format-char/name parsing, category priority tests, cache hit/miss and invalidation tests, built-in char/OSType/vector summaries, typedef/reference/pointer/array formatter matches, dynamic-value static fallback, language hardcoded formatter lookup, and one-line summary decisions.

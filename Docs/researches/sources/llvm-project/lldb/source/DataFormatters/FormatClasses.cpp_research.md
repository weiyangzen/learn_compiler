# Research: sources/llvm-project/lldb/source/DataFormatters/FormatClasses.cpp

## Purpose

`FormatClasses.cpp` implements `FormattersMatchData`, the lazy lookup context used when resolving data formatters for a `ValueObject`. It captures the value object, dynamic-value policy, cache key, possible match candidates, and candidate languages.

## Important APIs and Data Structures

- `FormattersMatchData` stores `ValueObject &`, `DynamicValueType`, a lazy `FormattersMatchVector` plus initialized flag, `ConstString` cache key, and `CandidateLanguagesVector`.
- The constructor computes `m_type_for_cache` with `FormatManager::GetTypeForCache()` and language candidates with `FormatManager::GetCandidateLanguages()`.
- Accessors return matches, cache key, language list, value object, and dynamic-value type.

## Control Flow

Construction performs only cheap cache/language setup. `GetMatchesVector()` lazily calls `FormatManager::GetPossibleMatches()` the first time matches are needed, stores the result, and marks it initialized. Subsequent calls return the cached vector.

## Dependencies

The file depends on `FormatClasses.h`, `FormatManager`, `ValueObject`, `ConstString`, `FormattersMatchVector`, and language/dynamic-value enums.

## Integration Points

`FormatManager`, `TypeCategoryMap`, and `LanguageCategory` pass this object through formatter lookup so expensive match expansion happens only after cache lookup fails.

## Risks

The match vector is returned by value, so large candidate lists are copied. The object holds a `ValueObject &`, so it must not outlive the lookup stack. The cache key is computed before match expansion and may be empty for types requiring dynamic resolution.

## Test/Build Signals

Build signals include formatter lookup compilation. Runtime signals include cache-first formatter lookup, lazy generation of possible matches, dynamic/static type cache-key selection, and candidate-language behavior for C/C++/Objective-C values.

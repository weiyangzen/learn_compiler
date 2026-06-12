# Research: sources/llvm-project/lldb/include/lldb/DataFormatters/LanguageCategory.h

## Purpose
Groups formatter lookup state for a specific programming language.

## Important APIs/Data Structures
`LanguageCategory` owns or references a `TypeCategoryImpl`, a `FormatCache`, and hardcoded finder collections. Public APIs include templated `Get`, `GetCategory`, `GetFormatCache`, and `GetHardcodedFinder`.

## Control Flow
`FormatManager` asks a language category for a formatter using `FormattersMatchData`. The category checks hardcoded and registered language-specific formatters and can cache results.

## Dependencies
Uses `TypeCategory`, `FormatCache`, `FormatClasses`, `ValueObject`, and LLDB language/dynamic-value types.

## Integration Points
Language plugins and `FormatManager::GetCategoryForLanguage` use this layer to separate C++, Swift, Objective-C, and other language-specific formatters.

## Risks
Language selection affects formatter precedence. Cache keys must distinguish dynamic type and language-sensitive results.

## Test/Build Signals
Tests should verify language-specific lookup, hardcoded finder invocation, cache hits, and fallback behavior when language is unknown.

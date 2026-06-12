# Research: sources/llvm-project/lldb/source/API/SBTypeSummary.cpp

## Purpose

`SBTypeSummary.cpp` implements public value summary formatters and summary options. It supports summary strings, script function names, inline script code, C++ callbacks, language/capping options, and mutation of registered summary objects.

## Important APIs and Data Structures

- `SBTypeSummaryOptions` owns a `TypeSummaryOptions` and exposes language and capping settings.
- `SBTypeSummary` stores a `TypeSummaryImplSP`.
- Factory APIs create `StringSummaryFormat`, `ScriptSummaryFormat`, or `CXXFunctionSummaryFormat` implementations.
- Summary APIs expose kind checks, data retrieval, pointer-match depth, options, string/function/script setters, descriptions, and `DoesPrintValue()`.
- `CopyOnWrite_Impl()` and `ChangeSummaryType()` manage shared implementations and kind transitions.

## Control Flow

Factories reject null or empty data except callback creation, which wraps a public callback in a private formatter lambda that converts `ValueObject`, `Stream`, and options into `SBValue`, `SBStream`, and `SBTypeSummaryOptions`. Getters inspect the dynamic formatter kind with LLVM casting helpers. Mutators ensure validity, perform copy-on-write when needed, and convert between string and script implementations before setting data. Semantic equality compares kind and options, with callback/internal summaries handled by implementation identity.

## Dependencies

The file depends on `SBTypeSummary`, `SBValue`, `SBStream`, `DataVisualization` summary implementations, `TypeSummaryOptions`, `ValueObject`, `Utils.h` clone helpers, LLVM casting, and instrumentation.

## Integration Points

Summaries are registered through `SBTypeCategory` and used by `SBValue` rendering and command-line display. Callback summaries bridge C++ API clients into LLDB's private formatter engine, while script summaries integrate with interpreter-backed formatter creation.

## Risks

Script summaries depend on interpreter support and valid script text or function names. Callback summaries must correctly marshal streams and values without losing output. Copy-on-write and kind conversion must avoid mutating shared registered formatters. `IsEqualTo()` intentionally ignores some data fields for script/string summaries beyond kind and options, so it is not a complete textual comparison.

## Test/Build Signals

Tests should cover all factory forms, callback invocation, language/capping options, pointer-match depth, string/script mutation, copy-on-write behavior, category registration, and `DoesPrintValue()` decisions. Build signals include compatibility with formatter subclasses and callback type signatures.

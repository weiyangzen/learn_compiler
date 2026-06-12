# Research: sources/llvm-project/lldb/source/API/SBLanguageRuntime.cpp

## Purpose
`SBLanguageRuntime.cpp` exposes language metadata and exception-breakpoint support through static `SBLanguageRuntime` APIs.

## Important APIs/data structures
The file maps public calls to `lldb_private::Language`: `GetLanguageTypeFromString`, `GetNameForLanguageType`, `LanguageIsCPlusPlus`, `LanguageIsObjC`, `LanguageIsCFamily`, `SupportsExceptionBreakpointsOnThrow`, `SupportsExceptionBreakpointsOnCatch`, `GetThrowKeywordForLanguage`, and `GetCatchKeywordForLanguage`.

## Control flow
Simple classification and name APIs delegate directly to `Language`. Exception support and keyword APIs first call `Language::FindPlugin(language)` and return plugin-provided behavior or false/null when no plugin is available.

## Dependencies
Dependencies are limited to `lldb/Target/Language.h`, instrumentation, and `ConstString` through included LLDB utilities.

## Integration points
This file supports frontends and scripts that need language classification, user-facing names, or language-specific exception breakpoint keywords without constructing targets or processes.

## Risks
Results depend on registered language plugins. Missing plugins produce conservative false/null values. `GetLanguageTypeFromString` passes `llvm::StringRef(string)` directly, so callers should avoid null unless `StringRef` construction in the current LLVM version safely handles it.

## Test/build signals
Tests should cover known language names, C-family classification, plugin-backed throw/catch support, and unknown-language fallbacks. Build signals are changes in the `Language` plugin API or public `LanguageType` enums.

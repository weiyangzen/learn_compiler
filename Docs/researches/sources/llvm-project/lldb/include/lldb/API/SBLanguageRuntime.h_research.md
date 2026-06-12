# Research: sources/llvm-project/lldb/include/lldb/API/SBLanguageRuntime.h

## Purpose
`SBLanguageRuntime` provides static language-runtime utility queries to SB clients. It translates language names, classifies language families, and exposes exception-breakpoint keyword support.

## Important APIs/Data Structures
Static APIs include `GetLanguageTypeFromString`, `GetNameForLanguageType`, `LanguageIsCPlusPlus`, `LanguageIsObjC`, `LanguageIsCFamily`, `SupportsExceptionBreakpointsOnThrow`, `SupportsExceptionBreakpointsOnCatch`, `GetThrowKeywordForLanguage`, and `GetCatchKeywordForLanguage`.

## Control Flow
Clients call these helpers before creating language-dependent breakpoints, configuring expression parsing, or rendering UI choices. There is no instance state.

## Dependencies
Includes `SBDefines.h` and uses `lldb::LanguageType`.

## Integration Points
Supports exception breakpoint creation, expression option language selection, and frontend language displays.

## Risks
Language taxonomy and keyword support must stay synchronized with LLDB runtime plugins. Unknown or newly added languages can return defaults that clients must handle.

## Test/Build Signals
Tests should validate known language name mappings, C-family classification, ObjC/C++ predicates, and throw/catch keyword behavior for supported and unsupported languages.

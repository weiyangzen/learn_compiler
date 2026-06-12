# Research: sources/llvm-project/clang-tools-extra/clang-tidy/ClangTidyCheck.cpp

## Purpose
`ClangTidyCheck.cpp` implements the base check diagnostics and option-access layer used by every clang-tidy check.

## Important APIs/Data Structures
Important APIs are `ClangTidyCheck` construction, `diag()`, `configurationDiag()`, the internal `run()` callback forwarding to `check()`, and `ClangTidyCheck::OptionsView`. `OptionsView` implements local option lookup, local-or-global lookup with priority, bool/integer/enum parsing, option collection, option storage, and diagnostics for invalid values.

## Control Flow
A check is constructed with a check name and context, creating an `OptionsView` over the current `CheckOptions`. MatchFinder invokes `run()`, which delegates to the virtual `check()`. Option reads first record requested keys when an options collector is active, then find check-prefixed or global entries. Invalid bools, integers, or enums emit `clang-tidy-config` diagnostics through the context.

## Dependencies
The implementation depends on `ClangTidyCheck.h`, `ClangTidyDiagnosticConsumer`, LLVM `StringRef`/`StringSet`, YAML bool parsing, and the context-owned option map and diagnostic engine.

## Integration Points
All concrete checks inherit this behavior. Module option discovery uses `storeOptions()`, configuration validation uses `configurationDiag()`, and `getAllChecksAndOptions()` relies on option collection triggered by constructors and option reads.

## Risks
Option priority is meaningful only when providers populate `ClangTidyValue::Priority`. Enum parsing uses edit distance for suggestions but only if a specialized `OptionEnumMapping` exists. Numeric bool parsing is retained for compatibility, which broadens accepted input beyond YAML booleans.

## Test/Build Signals
Build signals are successful template instantiation for check option access and explicit bool specializations. Test signals include malformed option diagnostics, local option precedence over global options at equal or higher priority, enum suggestion diagnostics, and stored option serialization.


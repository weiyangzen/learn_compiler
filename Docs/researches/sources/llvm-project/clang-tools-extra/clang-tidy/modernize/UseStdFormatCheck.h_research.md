# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseStdFormatCheck.h

## Purpose
Declares the `UseStdFormatCheck` clang-tidy check and its configuration state for format-function modernization.

## Important APIs/Data Structures
The class stores strictness, function-name regexes, replacement function/header settings, an `IncludeInserter`, and a `Preprocessor *` used by the converter.

## Control Flow
The check is active in C++20 when targeting `std::format`; custom replacement functions only require C++.

## Dependencies
Depends on `ClangTidyCheck` and `utils/IncludeInserter.h`.

## Integration Points
Integrated with clang-tidy option serialization and traversal `TK_IgnoreUnlessSpelledInSource`.

## Risks
A null `PP` would break conversion, so the implementation relies on `registerPPCallbacks` running before diagnostics.

## Test/Build Signals
Build/test signals include option round-tripping and language-version gating for `std::format` versus custom functions.

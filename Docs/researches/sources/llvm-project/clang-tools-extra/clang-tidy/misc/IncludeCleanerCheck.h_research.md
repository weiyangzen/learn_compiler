# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/IncludeCleanerCheck.h

## Purpose
Declares the clang-tidy wrapper around include-cleaner analysis for unused and missing includes in the main file.

## Important APIs/Data Structures
`IncludeCleanerCheck` derives from `ClangTidyCheck`, overrides matcher registration, PP callback registration, option storage, language support, and check execution. It owns `RecordedPP`, `PragmaIncludes`, a `Preprocessor` pointer, ignore header strings, feature toggles, and compiled regexes.

## Control Flow
The class records preprocessing, matches the translation unit, then performs full include-cleaner analysis in `check`. `shouldIgnore` centralizes configured header filtering.

## Dependencies
Includes clang-tidy diagnostics/options, clang-include-cleaner record/types, Clang preprocessor/header search APIs, AST matchers, LLVM regex, and vector storage.

## Integration Points
Registered by the misc module as `misc-include-cleaner`; uses clang-tidy current-file and diagnostic self-containment settings.

## Risks
The stored raw `Preprocessor *` must be set by callbacks before `check` runs. Regex configuration and feature toggles control whether any diagnostics are produced.

## Test/Build Signals
Build should verify include-cleaner library availability. Tests should cover option storage, ObjC exclusion, and both PP-recording and AST-check phases.

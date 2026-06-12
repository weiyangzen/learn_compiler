# Research: sources/llvm-project/clang-tools-extra/clang-tidy/utils/HeaderGuard.cpp

## Purpose
`HeaderGuard.cpp` implements a reusable clang-tidy base check for detecting, correcting, and inserting header guards.

## Important APIs/data structures
- `HeaderGuardPPCallbacks` collects file entries, successful `#ifndef`s, macro definitions, and matching `#endif` locations.
- `checkHeaderGuardDefinition()` compares existing guard names with the preferred guard returned by the derived check.
- `checkEndifComment()` rewrites trailing `#endif` comments.
- `checkGuardlessHeaders()` emits fixes for user headers that were entered but had no recognized guard.
- `HeaderGuardCheck` virtual hooks control guard naming, whether to fix existing guards, whether to add missing guards, and comment formatting.

## Control flow
The check registers preprocessor callbacks. During preprocessing, it records user files, guard-related conditionals, macros, and endif locations. At end of main file, it uses Clang's `MacroInfo::isUsedForHeaderGuard()` to identify real guards, removes guarded files from the missing-guard set, applies naming and endif-comment diagnostics, then diagnoses remaining guardless headers and clears state.

## Dependencies
The file depends on `PPCallbacks`, `Preprocessor`, `CompilerInstance`-level source management, `FileExtensionsUtils`, `llvm::sys::path::remove_dots`, and `ClangTidyCheck` diagnostics.

## Integration points
Derived checks implement `getHeaderGuard()` and may override policy hooks for project-specific naming. The base class supplies the preprocessor callback lifecycle and fix-it generation used by concrete header-guard checks.

## Risks
Fixes rely on preprocessor-recognized header guards and simple insertion at file start/end; top comments, pragmas, code outside guards, escaped newlines in `#endif`, and unusual macro layouts can suppress or limit fixes. The default sanitizer strips leading underscores to avoid reserved identifiers.

## Test/build signals
Tests should cover correct guards, renamed guards, optional trailing underscore behavior, missing `#endif` comments, guardless headers, code outside guarded regions, non-header extensions, and escaped newline comments. Build coverage comes through clang-tidy utils and derived checks.

# Research: sources/llvm-project/clang-tools-extra/clang-tidy/portability/RestrictSystemIncludesCheck.h

## Purpose
This public declaration enforces an allow-list for system headers and reports disallowed inclusions. It belongs to the `portability` clang-tidy area and participates in the normal ClangTidyCheck matcher/diagnostic lifecycle. The file is 82 lines long in this checkout.

## Important APIs/data structures
- includes `"../ClangTidyCheck.h"`, `"../GlobList.h"`, `"clang/Lex/PPCallbacks.h"`
- declares `class RestrictSystemIncludesCheck : public ClangTidyCheck`
- declares `class RestrictedIncludesPPCallbacks : public PPCallbacks`
- stores state/configuration fields: `StringRef AllowedIncludes;`; `llvm::SmallDenseMap<FileID, FileIncludes> IncludeDirectives;`
- uses clang-tidy options: `Options.get("Includes", DefaultAllowedIncludes)),`

## Control flow
- hooks preprocessor callbacks through `registerPPCallbacks` for include/directive-level analysis.
- persists configurable options so `.clang-tidy` settings round-trip through clang-tidy configuration.

## Dependencies
- source-level include dependency `"../ClangTidyCheck.h"`
- source-level include dependency `"../GlobList.h"`
- source-level include dependency `"clang/Lex/PPCallbacks.h"`
- depends on lexer/source-manager utilities for precise source ranges and fix-it text.
- depends on preprocessor callback APIs instead of only AST traversal.

## Integration points
- paired implementation is expected to define `RestrictSystemIncludesCheck` behavior and module registration includes this header.
- integrates with preprocessing before semantic AST checks by observing includes or pragmas directly.

## Risks
- main risk is drift between the declaration/build glue and the paired implementation or module registration.

## Test/build signals
- this research was limited to `sources/llvm-project/clang-tools-extra/clang-tidy/portability/RestrictSystemIncludesCheck.h` and did not inspect external tests or unlisted project files.
- header build signal is compile-time: it must remain self-consistent with included base classes, declarations, and the paired `.cpp`.
- option parsing should be tested with default and configured `.clang-tidy` values.

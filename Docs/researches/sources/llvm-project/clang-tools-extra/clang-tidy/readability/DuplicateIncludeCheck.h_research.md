# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/DuplicateIncludeCheck.h

## Purpose
This public declaration tracks include directives in a file and reports repeated includes. It belongs to the `readability` clang-tidy area and participates in the normal ClangTidyCheck matcher/diagnostic lifecycle. The file is 36 lines long in this checkout.

## Important APIs/data structures
- includes `"../ClangTidyCheck.h"`
- declares `class DuplicateIncludeCheck : public ClangTidyCheck`
- stores state/configuration fields: `const std::vector<StringRef> IgnoredFilesList;`

## Control flow
- hooks preprocessor callbacks through `registerPPCallbacks` for include/directive-level analysis.
- persists configurable options so `.clang-tidy` settings round-trip through clang-tidy configuration.

## Dependencies
- source-level include dependency `"../ClangTidyCheck.h"`
- depends on lexer/source-manager utilities for precise source ranges and fix-it text.
- depends on preprocessor callback APIs instead of only AST traversal.

## Integration points
- paired implementation is expected to define `DuplicateIncludeCheck` behavior and module registration includes this header.
- integrates with preprocessing before semantic AST checks by observing includes or pragmas directly.

## Risks
- main risk is drift between the declaration/build glue and the paired implementation or module registration.

## Test/build signals
- this research was limited to `sources/llvm-project/clang-tools-extra/clang-tidy/readability/DuplicateIncludeCheck.h` and did not inspect external tests or unlisted project files.
- header build signal is compile-time: it must remain self-consistent with included base classes, declarations, and the paired `.cpp`.

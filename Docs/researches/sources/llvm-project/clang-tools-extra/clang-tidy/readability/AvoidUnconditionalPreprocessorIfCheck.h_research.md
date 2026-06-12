# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/AvoidUnconditionalPreprocessorIfCheck.h

## Purpose
This public declaration detects preprocessor conditionals that are always enabled or disabled. It belongs to the `readability` clang-tidy area and participates in the normal ClangTidyCheck matcher/diagnostic lifecycle. The file is 32 lines long in this checkout.

## Important APIs/data structures
- includes `"../ClangTidyCheck.h"`
- declares `class AvoidUnconditionalPreprocessorIfCheck : public ClangTidyCheck`

## Control flow
- hooks preprocessor callbacks through `registerPPCallbacks` for include/directive-level analysis.

## Dependencies
- source-level include dependency `"../ClangTidyCheck.h"`
- depends on lexer/source-manager utilities for precise source ranges and fix-it text.
- depends on preprocessor callback APIs instead of only AST traversal.

## Integration points
- paired implementation is expected to define `AvoidUnconditionalPreprocessorIfCheck` behavior and module registration includes this header.
- integrates with preprocessing before semantic AST checks by observing includes or pragmas directly.

## Risks
- main risk is drift between the declaration/build glue and the paired implementation or module registration.

## Test/build signals
- this research was limited to `sources/llvm-project/clang-tools-extra/clang-tidy/readability/AvoidUnconditionalPreprocessorIfCheck.h` and did not inspect external tests or unlisted project files.
- header build signal is compile-time: it must remain self-consistent with included base classes, declarations, and the paired `.cpp`.

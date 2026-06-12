# Research: sources/llvm-project/clang-tools-extra/clang-tidy/performance/UnnecessaryValueParamCheck.h

## Purpose
This public declaration detects by-value parameters that are only read and should be passed by const reference. It belongs to the `performance` clang-tidy area and participates in the normal ClangTidyCheck matcher/diagnostic lifecycle. The file is 54 lines long in this checkout.

## Important APIs/data structures
- includes `"../ClangTidyCheck.h"`, `"../utils/IncludeInserter.h"`, `"clang/Analysis/Analyses/ExprMutationAnalyzer.h"`
- declares `class UnnecessaryValueParamCheck : public ClangTidyCheck`
- stores state/configuration fields: `utils::IncludeInserter Inserter;`; `const std::vector<StringRef> AllowedTypes;`; `bool IgnoreCoroutines;`

## Control flow
- hooks preprocessor callbacks through `registerPPCallbacks` for include/directive-level analysis.
- runs during AST matcher registration and binds matched nodes for `check` callbacks.
- the `check` path retrieves bound AST nodes, validates source locations and types, then emits diagnostics and optional fix-its.
- persists configurable options so `.clang-tidy` settings round-trip through clang-tidy configuration.

## Dependencies
- source-level include dependency `"../ClangTidyCheck.h"`
- source-level include dependency `"../utils/IncludeInserter.h"`
- source-level include dependency `"clang/Analysis/Analyses/ExprMutationAnalyzer.h"`
- depends on Clang AST matcher APIs for pattern detection.
- depends on lexer/source-manager utilities for precise source ranges and fix-it text.
- uses clang-tidy utility helpers from the local tooling support libraries.
- depends on preprocessor callback APIs instead of only AST traversal.

## Integration points
- paired implementation is expected to define `UnnecessaryValueParamCheck` behavior and module registration includes this header.
- integrates with preprocessing before semantic AST checks by observing includes or pragmas directly.

## Risks
- language-standard gating affects whether matchers should run and whether suggested replacement APIs exist.

## Test/build signals
- this research was limited to `sources/llvm-project/clang-tools-extra/clang-tidy/performance/UnnecessaryValueParamCheck.h` and did not inspect external tests or unlisted project files.
- header build signal is compile-time: it must remain self-consistent with included base classes, declarations, and the paired `.cpp`.

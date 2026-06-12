# Research: sources/llvm-project/clang-tools-extra/clang-tidy/performance/TypePromotionInMathFnCheck.h

## Purpose
This public declaration detects float arguments promoted through double math functions and suggests single-precision alternatives. It belongs to the `performance` clang-tidy area and participates in the normal ClangTidyCheck matcher/diagnostic lifecycle. The file is 42 lines long in this checkout.

## Important APIs/data structures
- includes `"../ClangTidyCheck.h"`, `"../utils/IncludeInserter.h"`
- declares `class TypePromotionInMathFnCheck : public ClangTidyCheck`
- stores state/configuration fields: `utils::IncludeInserter IncludeInserter;`

## Control flow
- hooks preprocessor callbacks through `registerPPCallbacks` for include/directive-level analysis.
- runs during AST matcher registration and binds matched nodes for `check` callbacks.
- the `check` path retrieves bound AST nodes, validates source locations and types, then emits diagnostics and optional fix-its.
- persists configurable options so `.clang-tidy` settings round-trip through clang-tidy configuration.

## Dependencies
- source-level include dependency `"../ClangTidyCheck.h"`
- source-level include dependency `"../utils/IncludeInserter.h"`
- depends on Clang AST matcher APIs for pattern detection.
- depends on lexer/source-manager utilities for precise source ranges and fix-it text.
- uses clang-tidy utility helpers from the local tooling support libraries.
- depends on preprocessor callback APIs instead of only AST traversal.

## Integration points
- paired implementation is expected to define `TypePromotionInMathFnCheck` behavior and module registration includes this header.
- integrates with preprocessing before semantic AST checks by observing includes or pragmas directly.

## Risks
- main risk is drift between the declaration/build glue and the paired implementation or module registration.

## Test/build signals
- this research was limited to `sources/llvm-project/clang-tools-extra/clang-tidy/performance/TypePromotionInMathFnCheck.h` and did not inspect external tests or unlisted project files.
- header build signal is compile-time: it must remain self-consistent with included base classes, declarations, and the paired `.cpp`.

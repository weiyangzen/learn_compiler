# Research: sources/llvm-project/clang-tools-extra/clang-tidy/performance/UseStdMoveCheck.cpp

## Purpose
This implementation detects rvalue-reference parameters that are forwarded as lvalues and should be wrapped in std::move. It belongs to the `performance` clang-tidy area and participates in the normal ClangTidyCheck matcher/diagnostic lifecycle. The file is 187 lines long in this checkout.

## Important APIs/data structures
- includes `"UseStdMoveCheck.h"`, `"../utils/DeclRefExprUtils.h"`, `"clang/AST/Expr.h"`, `"clang/AST/ExprCXX.h"`, `"clang/ASTMatchers/ASTMatchers.h"`, `"clang/Analysis/Analyses/CFGReachabilityAnalysis.h"`, `"clang/Lex/Lexer.h"`, `"llvm/ADT/DenseMap.h"`, and 1 more
- defines methods: `UseStdMoveCheck::registerMatchers`, `UseStdMoveCheck::check`, `FixItHint::CreateReplacement`, `CFG::buildCFG`
- diagnostic: "'%0' could be moved here std::move( )"
- defines local AST matcher helpers with `AST_MATCHER`/`AST_MATCHER_P` macros.

## Control flow
- registers matcher: AssignOperatorExpr, this)
- runs during AST matcher registration and binds matched nodes for `check` callbacks.
- the `check` path retrieves bound AST nodes, validates source locations and types, then emits diagnostics and optional fix-its.

## Dependencies
- source-level include dependency `"UseStdMoveCheck.h"`
- source-level include dependency `"../utils/DeclRefExprUtils.h"`
- source-level include dependency `"clang/AST/Expr.h"`
- source-level include dependency `"clang/AST/ExprCXX.h"`
- source-level include dependency `"clang/ASTMatchers/ASTMatchers.h"`
- source-level include dependency `"clang/Analysis/Analyses/CFGReachabilityAnalysis.h"`
- source-level include dependency `"clang/Lex/Lexer.h"`
- source-level include dependency `"llvm/ADT/DenseMap.h"`
- source-level include dependency `"llvm/ADT/STLExtras.h"`
- depends on Clang AST matcher APIs for pattern detection.
- depends on lexer/source-manager utilities for precise source ranges and fix-it text.
- uses clang-tidy utility helpers from the local tooling support libraries.

## Integration points
- paired header declares `UseStdMoveCheck` for module registration and external construction by clang-tidy factories.

## Risks
- fix-it correctness depends on valid source ranges, spelling locations, and macro handling; bad ranges can produce invalid edits.
- macro expansions require conservative handling to avoid diagnostics or fixes at misleading locations.
- type matching can create false positives/negatives around aliases, templates, dependent types, and implicit conversions.

## Test/build signals
- this research was limited to `sources/llvm-project/clang-tools-extra/clang-tidy/performance/UseStdMoveCheck.cpp` and did not inspect external tests or unlisted project files.
- implementation build signal is compile/link success through its module target plus clang-tidy runtime behavior when the registered check is enabled.
- diagnostic strings and fix-it paths should be covered by clang-tidy style regression tests, though those tests are outside the listed source set.

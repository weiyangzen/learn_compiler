# Research: sources/llvm-project/clang-tools-extra/clang-tidy/performance/InefficientVectorOperationCheck.cpp

## Purpose
This implementation detects repeated vector-like insertions inside loops where a reserve call can avoid reallocations. It belongs to the `performance` clang-tidy area and participates in the normal ClangTidyCheck matcher/diagnostic lifecycle. The file is 273 lines long in this checkout.

## Important APIs/data structures
- includes `"InefficientVectorOperationCheck.h"`, `"../utils/DeclRefExprUtils.h"`, `"../utils/OptionsUtils.h"`, `"clang/AST/ASTContext.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`, `"clang/Lex/Lexer.h"`
- defines methods: `InefficientVectorOperationCheck::storeOptions`, `InefficientVectorOperationCheck::addMatcher`, `InefficientVectorOperationCheck::registerMatchers`, `InefficientVectorOperationCheck::check`, `InefficientVectorOperationCheck::InefficientVectorOperationCheck`, `CharSourceRange::getTokenRange`, `Lexer::getSourceText`, `CharSourceRange::getTokenRange`
- uses clang-tidy options: `Options.get("VectorLikeClasses", "::std::vector"))),`; `Options.get("EnableProto", false)) {}`; `Options.store(Opts, "VectorLikeClasses",`; `Options.store(Opts, "EnableProto", EnableProto)`
- defines local AST matcher helpers with `AST_MATCHER`/`AST_MATCHER_P` macros.

## Control flow
- registers matcher: forStmt(hasLoopInit(LoopVarInit), hasCondition(binaryOperator( hasOperatorName("<"), hasLHS(RefersToLoopVar), hasRHS(expr(unless(hasDescendant(expr(RefersToLoopVar)))) .bind(LoopEndExprName)))), hasIncrement(unaryOperator(hasOperatorName("++"), hasUnaryOperand...
- registers matcher: cxxForRangeStmt( hasRangeInit( anyOf(declRefExpr(supportedContainerTypesMatcher()), memberExpr(hasObjectExpression(unless(hasSideEffects())), supportedContainerTypesMatcher()))), HasInterestingLoopBody, InInterestingCompoundStmt) .bind(RangeLoopName), this)
- runs during AST matcher registration and binds matched nodes for `check` callbacks.
- the `check` path retrieves bound AST nodes, validates source locations and types, then emits diagnostics and optional fix-its.
- persists configurable options so `.clang-tidy` settings round-trip through clang-tidy configuration.

## Dependencies
- source-level include dependency `"InefficientVectorOperationCheck.h"`
- source-level include dependency `"../utils/DeclRefExprUtils.h"`
- source-level include dependency `"../utils/OptionsUtils.h"`
- source-level include dependency `"clang/AST/ASTContext.h"`
- source-level include dependency `"clang/ASTMatchers/ASTMatchFinder.h"`
- source-level include dependency `"clang/Lex/Lexer.h"`
- depends on Clang AST matcher APIs for pattern detection.
- depends on lexer/source-manager utilities for precise source ranges and fix-it text.
- uses clang-tidy utility helpers from the local tooling support libraries.

## Integration points
- paired header declares `InefficientVectorOperationCheck` for module registration and external construction by clang-tidy factories.

## Risks
- fix-it correctness depends on valid source ranges, spelling locations, and macro handling; bad ranges can produce invalid edits.
- language-standard gating affects whether matchers should run and whether suggested replacement APIs exist.
- type matching can create false positives/negatives around aliases, templates, dependent types, and implicit conversions.

## Test/build signals
- this research was limited to `sources/llvm-project/clang-tools-extra/clang-tidy/performance/InefficientVectorOperationCheck.cpp` and did not inspect external tests or unlisted project files.
- implementation build signal is compile/link success through its module target plus clang-tidy runtime behavior when the registered check is enabled.
- diagnostic strings and fix-it paths should be covered by clang-tidy style regression tests, though those tests are outside the listed source set.
- option parsing should be tested with default and configured `.clang-tidy` values.

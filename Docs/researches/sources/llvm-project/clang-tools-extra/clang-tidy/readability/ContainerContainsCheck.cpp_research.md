# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/ContainerContainsCheck.cpp

## Purpose
This implementation rewrites common find/count/contains idioms to container contains calls when available. It belongs to the `readability` clang-tidy area and participates in the normal ClangTidyCheck matcher/diagnostic lifecycle. The file is 129 lines long in this checkout.

## Important APIs/data structures
- includes `"ContainerContainsCheck.h"`, `"clang/AST/ASTContext.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`, `"clang/Lex/Lexer.h"`
- defines methods: `ContainerContainsCheck::registerMatchers`, `ContainerContainsCheck::check`, `CharSourceRange::getTokenRange`, `CharSourceRange::getTokenRange`
- diagnostic: "use '%0' to check for membership"

## Control flow
- registers matcher: traverse(TK_AsIs, implicitCastExpr(hasImplicitDestinationType(booleanType()), hasSourceExpression(CountCall)) .bind("positiveComparison")), this)
- registers matcher: binaryOperation( anyOf(allOf(PositiveComparison, expr().bind("positiveComparison")), allOf(NegativeComparison, expr().bind("negativeComparison")))), this)
- runs during AST matcher registration and binds matched nodes for `check` callbacks.
- the `check` path retrieves bound AST nodes, validates source locations and types, then emits diagnostics and optional fix-its.

## Dependencies
- source-level include dependency `"ContainerContainsCheck.h"`
- source-level include dependency `"clang/AST/ASTContext.h"`
- source-level include dependency `"clang/ASTMatchers/ASTMatchFinder.h"`
- source-level include dependency `"clang/Lex/Lexer.h"`
- depends on Clang AST matcher APIs for pattern detection.
- depends on lexer/source-manager utilities for precise source ranges and fix-it text.

## Integration points
- paired header declares `ContainerContainsCheck` for module registration and external construction by clang-tidy factories.

## Risks
- fix-it correctness depends on valid source ranges, spelling locations, and macro handling; bad ranges can produce invalid edits.
- macro expansions require conservative handling to avoid diagnostics or fixes at misleading locations.
- language-standard gating affects whether matchers should run and whether suggested replacement APIs exist.

## Test/build signals
- this research was limited to `sources/llvm-project/clang-tools-extra/clang-tidy/readability/ContainerContainsCheck.cpp` and did not inspect external tests or unlisted project files.
- implementation build signal is compile/link success through its module target plus clang-tidy runtime behavior when the registered check is enabled.
- diagnostic strings and fix-it paths should be covered by clang-tidy style regression tests, though those tests are outside the listed source set.

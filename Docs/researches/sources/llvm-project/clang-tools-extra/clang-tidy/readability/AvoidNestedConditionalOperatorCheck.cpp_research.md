# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/AvoidNestedConditionalOperatorCheck.cpp

## Purpose
This implementation detects nested conditional operators that hurt readability. It belongs to the `readability` clang-tidy area and participates in the normal ClangTidyCheck matcher/diagnostic lifecycle. The file is 52 lines long in this checkout.

## Important APIs/data structures
- includes `"AvoidNestedConditionalOperatorCheck.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`, `"clang/ASTMatchers/ASTMatchers.h"`, `"clang/Basic/DiagnosticIDs.h"`
- defines methods: `AvoidNestedConditionalOperatorCheck::registerMatchers`, `AvoidNestedConditionalOperatorCheck::check`
- diagnostic: "conditional operator is used as sub-expression of parent conditional operator, refrain from using nested conditional operators"
- diagnostic: "parent conditional operator here"

## Control flow
- registers matcher: conditionalOperator( anyOf( hasCondition(ignoringParenCasts( conditionalOperator().bind("nested-conditional-operator"))), hasTrueExpression(ignoringParenCasts( conditionalOperator().bind("nested-conditional-operator"))), hasFalseExpression(ignoringParenCasts( ...
- runs during AST matcher registration and binds matched nodes for `check` callbacks.
- the `check` path retrieves bound AST nodes, validates source locations and types, then emits diagnostics and optional fix-its.

## Dependencies
- source-level include dependency `"AvoidNestedConditionalOperatorCheck.h"`
- source-level include dependency `"clang/ASTMatchers/ASTMatchFinder.h"`
- source-level include dependency `"clang/ASTMatchers/ASTMatchers.h"`
- source-level include dependency `"clang/Basic/DiagnosticIDs.h"`
- depends on Clang AST matcher APIs for pattern detection.
- uses clang-tidy utility helpers from the local tooling support libraries.

## Integration points
- paired header declares `AvoidNestedConditionalOperatorCheck` for module registration and external construction by clang-tidy factories.

## Risks
- macro expansions require conservative handling to avoid diagnostics or fixes at misleading locations.

## Test/build signals
- this research was limited to `sources/llvm-project/clang-tools-extra/clang-tidy/readability/AvoidNestedConditionalOperatorCheck.cpp` and did not inspect external tests or unlisted project files.
- implementation build signal is compile/link success through its module target plus clang-tidy runtime behavior when the registered check is enabled.
- diagnostic strings and fix-it paths should be covered by clang-tidy style regression tests, though those tests are outside the listed source set.

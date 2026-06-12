# Research: sources/llvm-project/clang-tools-extra/clang-tidy/performance/NoIntToPtrCheck.cpp

## Purpose
This implementation detects integer-to-pointer casts that can hide non-portable or unsafe pointer construction. It belongs to the `performance` clang-tidy area and participates in the normal ClangTidyCheck matcher/diagnostic lifecycle. The file is 29 lines long in this checkout.

## Important APIs/data structures
- includes `"NoIntToPtrCheck.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`
- defines methods: `NoIntToPtrCheck::registerMatchers`, `NoIntToPtrCheck::check`
- diagnostic: "integer to pointer cast pessimizes optimization opportunities"

## Control flow
- registers matcher: castExpr(hasCastKind(CK_IntegralToPointer), unless(hasSourceExpression(integerLiteral()))) .bind("x"), this)
- runs during AST matcher registration and binds matched nodes for `check` callbacks.
- the `check` path retrieves bound AST nodes, validates source locations and types, then emits diagnostics and optional fix-its.

## Dependencies
- source-level include dependency `"NoIntToPtrCheck.h"`
- source-level include dependency `"clang/ASTMatchers/ASTMatchFinder.h"`
- depends on Clang AST matcher APIs for pattern detection.

## Integration points
- paired header declares `NoIntToPtrCheck` for module registration and external construction by clang-tidy factories.

## Risks
- main risk is drift between the declaration/build glue and the paired implementation or module registration.

## Test/build signals
- this research was limited to `sources/llvm-project/clang-tools-extra/clang-tidy/performance/NoIntToPtrCheck.cpp` and did not inspect external tests or unlisted project files.
- implementation build signal is compile/link success through its module target plus clang-tidy runtime behavior when the registered check is enabled.
- diagnostic strings and fix-it paths should be covered by clang-tidy style regression tests, though those tests are outside the listed source set.

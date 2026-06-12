# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/SimplifyBooleanExprCheck.h

## Purpose
Declares the check that simplifies boolean expressions involving constants and common redundant boolean control-flow idioms.

## Important APIs/Data Structures
`SimplifyBooleanExprCheck` derives from `ClangTidyCheck`, supports C++ and C23, and exposes private helpers for binary operators, conditional statements, assignments, compound returns, DeMorgan reporting, diagnostic emission, and macro bypassing. The nested `Visitor` class is forward-declared.

## Control Flow
The implementation registers a translation-unit matcher, constructs `Visitor`, and invokes the private replacement helpers as simplification patterns are encountered.

## Dependencies
Depends on `../ClangTidyCheck.h` and clang AST/source types through method signatures.

## Integration Points
Implemented by `SimplifyBooleanExprCheck.cpp` and registered by the readability module.

## Risks
The header exposes many private helper contracts; changes to visitor behavior must keep these signatures aligned. Spelled-source traversal is used even though the implementation also performs manual AST traversal.

## Test/Build Signals
Build validates all helper declarations and option fields. Runtime tests should verify each helper path indirectly through diagnostics and fix-its.

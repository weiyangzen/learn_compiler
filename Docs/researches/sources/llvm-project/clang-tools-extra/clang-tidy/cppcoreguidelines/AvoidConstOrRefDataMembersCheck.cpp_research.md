# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/AvoidConstOrRefDataMembersCheck.cpp

## Purpose
Implements warnings for const-qualified or reference data members in copyable or movable classes.

## Important APIs/data structures
Defines helper functions for copy/move constructibility and assignability, matchers `isMemberOfLambda` and `isCopyableOrMovable`, and distinct `ref`/`const` bindings.

## Control flow
`registerMatchers()` selects non-lambda fields that are references or const-qualified and whose containing record is copyable or movable. `check()` emits type-specific diagnostics.

## Dependencies
Uses CXX record special member queries, base class recursion for unresolved implicit operations, and AST matchers.

## Integration points
Registered in `CppCoreGuidelinesTidyModule.cpp` as `cppcoreguidelines-avoid-const-or-ref-data-members`.

## Risks
The special-member analysis is a local approximation and can be affected by unresolved templates or deleted operations; lambda closure fields are intentionally ignored.

## Test/build signals
Tests should cover const fields, reference fields, lambdas, movable-only/copyable classes, deleted operations, bases, and templates.

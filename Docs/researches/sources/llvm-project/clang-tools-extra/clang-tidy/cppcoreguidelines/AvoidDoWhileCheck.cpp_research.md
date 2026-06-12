# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/AvoidDoWhileCheck.cpp

## Purpose
Implements a simple C++ Core Guidelines warning for `do while` loops.

## Important APIs/data structures
Uses option `IgnoreMacros`, matcher binding `x`, and a fixed diagnostic.

## Control flow
`registerMatchers()` binds every `DoStmt`. `check()` skips macro-origin loops when configured and otherwise reports at the loop start.

## Dependencies
Uses AST matchers and clang-tidy option storage.

## Integration points
Registered by `CppCoreGuidelinesTidyModule.cpp` as `cppcoreguidelines-avoid-do-while`.

## Risks
The check is intentionally broad and stylistic; macro suppression only examines the begin location.

## Test/build signals
Tests should cover normal loops, macro-expanded loops, option storage, and C++ language gating from the header.

## Additional scope note
The implementation is intentionally small, so meaningful coverage comes from exercising option behavior and source locations rather than complicated control-flow scenarios.

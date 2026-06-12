# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/AvoidReferenceCoroutineParametersCheck.cpp

## Purpose
Implements C++20 Core Guidelines CP.53 by warning on coroutine function parameters passed by reference.

## Important APIs/data structures
Uses a function matcher binding `fnt` and iterates `ParmVarDecl` objects in `check()`.

## Control flow
`registerMatchers()` selects functions with at least one parameter and a `coroutineBodyStmt`. `check()` reports each parameter whose canonical type is a reference.

## Dependencies
Uses AST matchers, coroutine body matching, function parameter APIs, and C++20 language gating from the header.

## Integration points
Registered as `cppcoreguidelines-avoid-reference-coroutine-parameters` in the listed module.

## Risks
The check is syntactic and reports all reference parameters regardless of whether they are used after suspension.

## Test/build signals
Tests should cover reference and non-reference parameters, multiple diagnostics, coroutine/non-coroutine functions, and C++20 support.

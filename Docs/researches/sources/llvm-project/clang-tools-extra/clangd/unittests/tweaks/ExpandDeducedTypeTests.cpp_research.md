# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/tweaks/ExpandDeducedTypeTests.cpp

## Purpose
This file tests the `ExpandDeducedType` tweak, which replaces `auto`, `decltype(auto)`, and some `decltype(...)` spellings with the deduced concrete type when safe.

## Important APIs/data structures
It uses `TWEAK_TEST(ExpandDeducedType)`, `Header`, `ExtraArgs`, `EXPECT_AVAILABLE`, `EXPECT_UNAVAILABLE`, and `apply`. Tested type forms include primitive types, nested classes, namespaces, inline namespaces, local classes, pointers, function pointers/references, arrays, structured bindings, templates, lambda parameters, and C++20 constrained contexts.

## Control flow
The test builds a header with namespace/class fixtures, then applies the tweak to many annotated snippets. Expected results compare exact source rewrites for safe cases and `fail:` or unavailable results for dependent, function, lambda, array, structured-binding, and ambiguous generic-lambda cases.

## Dependencies
It depends on `TweakTesting.h`, gtest/gmock, and Clang type deduction/type-printing behavior.

## Integration points
The tweak uses clang semantic analysis to compute a type and source rewriting to replace only the deduced-type token/range. It affects editor refactoring/code-action behavior for common C++ type-expansion workflows.

## Risks
Type printing must respect context-shortening and avoid invalid syntax. Arrays, function types, lambdas, dependent types, and constrained/generic contexts are risky because expansion may be impossible, ambiguous, or syntactically invalid.

## Test/build signals
Passing indicates safe deduced-type expansions produce exact expected code and unsafe cases are rejected with stable failures or unavailability.

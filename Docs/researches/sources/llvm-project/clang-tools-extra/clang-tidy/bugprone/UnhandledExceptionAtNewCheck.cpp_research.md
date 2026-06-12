# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/UnhandledExceptionAtNewCheck.cpp

## Purpose
Implements warnings for throwing `new` expressions inside functions declared not to throw when no nearby handler catches allocation failure.

## Important APIs/data structures
Defines `hasHandlerFor` over `CXXTryStmt` catch types and `mayThrow` over `CXXNewExpr` operator-new declarations.

## Control flow
The matcher builds bad_alloc/exception type patterns, excludes new expressions inside matching try handlers, requires an ancestor `noexcept`/non-throwing function, and binds `new-expr`; `check()` reports the allocation expression.

## Dependencies
Uses AST matchers, C++ exception types, `FunctionProtoType::isNothrow`, and language gating from the header.

## Integration points
Implements `UnhandledExceptionAtNewCheck.h`; module registration is not included in this work item.

## Risks
Catches are recognized by canonical `std::bad_alloc`/`std::exception` value or reference types; custom allocators, aliases, or broader control-flow context may not be modeled.

## Test/build signals
Tests should cover nothrow operator new, normal throwing new, `noexcept` functions, catch-all, bad_alloc/exception catches, and exceptions-disabled modes.

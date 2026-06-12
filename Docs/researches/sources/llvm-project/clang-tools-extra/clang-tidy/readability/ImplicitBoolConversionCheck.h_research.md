# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/ImplicitBoolConversionCheck.h

## Purpose
Declares `ImplicitBoolConversionCheck`, the readability check for implicit conversions involving `bool`.

## Important APIs/Data Structures
The class derives from `ClangTidyCheck`, restricts support to languages with bool support or C99, stores four option booleans, and declares private handlers for casts to and from bool.

## Control Flow
Construction loads options. Clang-tidy calls `storeOptions`, `registerMatchers`, and `check`; the implementation dispatches to the private handlers based on bound matcher names.

## Dependencies
Depends on clang-tidy base APIs and clang AST classes `ImplicitCastExpr`, `Stmt`, and `ASTContext`.

## Integration Points
This header exposes the language support gate used by clang-tidy before running the check. Option members are consumed by matcher/filter logic and fix-it generation in the implementation.

## Risks
Language support and option defaults directly affect diagnostic scope. Handler signatures include `ASTContext`, making fix-it generation dependent on AST parent and source information.

## Test/Build Signals
Build validates override signatures. Tests should verify language-mode gating and option serialization for all four booleans.

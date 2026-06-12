# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/ReturnConstRefFromParameterCheck.cpp

## Purpose
Warns when a function returns a const reference parameter as a const reference result, which can create dangling references when callers pass temporaries.

## Important APIs/Data Structures
`ReturnConstRefFromParameterCheck` derives from `ClangTidyCheck`; it defines an AST matcher for `ParmVarDecl` with `[[clang::lifetimebound]]` and helpers comparing overload parameter types. Includes visible here: `ReturnConstRefFromParameterCheck.h`, `clang/AST/Attrs.inc`, `clang/AST/Expr.h`, `clang/ASTMatchers/ASTMatchFinder.h`, `clang/ASTMatchers/ASTMatchers.h`. Defined functions/methods include `ReturnConstRefFromParameterCheck::registerMatchers`, `ReturnConstRefFromParameterCheck::check`. This file registers 1 matcher callback(s) with `Finder->addMatcher`. Custom AST matchers declared here include `ParmVarDecl, hasLifetimeBoundAttr`. Diagnostic fragments include: `returning a constant reference parameter may cause use-after-free `.

## Control Flow
The matcher binds returns of const lvalue-reference parameters whose type matches the function return type; `check()` suppresses lifetime-bound parameters and rvalue-reference overload patterns, then diagnoses the returned expression range.

## Dependencies
Uses `Attrs.inc`, `Expr.h`, AST matchers, `QualType` canonicalization, overload lookup through redeclarations, and traversal-kind control. Includes visible here: `ReturnConstRefFromParameterCheck.h`, `clang/AST/Attrs.inc`, `clang/AST/Expr.h`, `clang/ASTMatchers/ASTMatchFinder.h`, `clang/ASTMatchers/ASTMatchers.h`. Defined functions/methods include `ReturnConstRefFromParameterCheck::registerMatchers`, `ReturnConstRefFromParameterCheck::check`. This file registers 1 matcher callback(s) with `Finder->addMatcher`. Custom AST matchers declared here include `ParmVarDecl, hasLifetimeBoundAttr`. Diagnostic fragments include: `returning a constant reference parameter may cause use-after-free `.

## Integration Points
The check runs in C++11 and later and participates in clang-tidy via matcher registration and diagnostics; it recognizes API designs that provide safer rvalue-reference overloads.

## Risks
The overload search is heuristic and the source contains FIXME notes; templates, anonymous namespaces, and overload sets can hide intended ownership behavior.

## Test/Build Signals
Build/test signals include C++11 gating, traversal kind, lifetime-bound suppression, and cases with/without rvalue-reference overloads.

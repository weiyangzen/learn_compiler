# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/PassByValueCheck.cpp

## Purpose
Implements `modernize-pass-by-value`, which finds constructor parameters copied into members and suggests passing by value plus `std::move`.

## Important APIs/Data Structures
Uses AST matchers over `CXXConstructorDecl`, `CXXCtorInitializer`, `CXXConstructExpr`, and `ParmVarDecl`. Local helpers include `isMoveConstructibleInBoundCXXRecordDecl`, `paramReferredExactlyOnce`, `hasRValueOverload`, and `collectParamDecls`. `utils::IncludeInserter` handles `<utility>`.

## Control Flow
The matcher binds constructors whose member initializer copy-constructs from a const-reference or non-const value parameter and whose target type is movable in the surrounding class context. `check` filters macro parameters, parameters used more than once, trivially copyable types, and overload sets that already contain rvalue-reference alternatives. It rewrites const-reference declarations to value declarations across redeclarations, wraps the initializer argument in `std::move`, and inserts `<utility>`.

## Dependencies
Depends on AST, recursive visitor traversal, AST matchers, lexer/source text APIs, preprocessor callbacks, and include insertion utilities.

## Integration Points
Registered by `ModernizeTidyModule.cpp` as `modernize-pass-by-value`. Options are `IncludeStyle`, `ValuesOnly`, and `IgnoreMacros`.

## Risks
Fix-its rely on accurate `TypeLoc`; typedef-hidden references intentionally suppress fixes. The exactly-once visitor is conservative but may miss semantic aliasing. Access checks for move constructors include friendship logic, which is subtle.

## Test/Build Signals
Tests should cover const-ref/value parameters, deleted/private move constructors, friend access, multiple redeclarations, rvalue overload pairs, macros, trivially copyable types, and include insertion.

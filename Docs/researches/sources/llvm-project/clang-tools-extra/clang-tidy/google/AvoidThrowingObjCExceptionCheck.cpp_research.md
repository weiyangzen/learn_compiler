# Research: sources/llvm-project/clang-tools-extra/clang-tidy/google/AvoidThrowingObjCExceptionCheck.cpp

## Purpose
Provides implementation for `AvoidThrowingObjCExceptionCheck` in the Google style clang-tidy area.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `AvoidThrowingObjCExceptionCheck`, `AvoidThrowingObjCExceptionCheck::registerMatchers`, `AvoidThrowingObjCExceptionCheck::check`; matcher bindings: `throwStmt`, `raiseException`; diagnostics include: `pass in NSError ** instead of throwing exception to indicate`; language gate: Objective-C.

## Control Flow
Clang-tidy calls `registerMatchers`, `check` during the check lifecycle; bound nodes are read from `MatchResult` in `check`.

## Dependencies
includes `"AvoidThrowingObjCExceptionCheck.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`; namespace context `clang::tidy::google::objc`; Clang AST matcher engine; source-manager/lexer APIs.

## Integration Points
Compiled with the paired header `AvoidThrowingObjCExceptionCheck.h` and registered through the owning `google` clang-tidy module.

## Risks
macro handling is a false-positive/false-negative boundary; type/name string matching can miss typedefs, aliases, or wrappers; diagnostics depend on expected bound-node combinations.

## Test/Build Signals
successful compilation in the `google` clang-tidy module; lit tests asserting expected diagnostics for each matcher binding; language-mode gating checks.

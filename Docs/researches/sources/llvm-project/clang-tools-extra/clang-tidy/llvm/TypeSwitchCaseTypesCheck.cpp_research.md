# Research: sources/llvm-project/clang-tools-extra/clang-tidy/llvm/TypeSwitchCaseTypesCheck.cpp

## Purpose
Implements simplification checks for `llvm::TypeSwitch::Case` calls that combine explicit template arguments and lambda parameter types.

## Important APIs/Data Structures
Important APIs are the matcher for `cxxMemberCallExpr` to `TypeSwitch::Case`, bound `lambda`, `member`, and `call` nodes, and `check()`'s template argument/type comparison logic.

## Control Flow
The matcher selects `.Case` member calls on `::llvm::TypeSwitch` with one lambda argument. `check()` requires exactly one explicit template argument and a one-parameter lambda. If the lambda parameter ultimately uses `auto`, it emits a warning plus notes pointing to the parameter and removable template type. If the lambda parameter type canonically matches the explicit `Case<T>` type, it diagnoses a redundant explicit template argument and removes `<T>` plus an optional `template` keyword when not macro-located.

## Dependencies
Depends on Clang AST matchers, lambda and template argument AST APIs, canonical type comparison, and fix-it hints.

## Integration Points
Registered as `llvm-type-switch-case-types`. It targets LLVM's `TypeSwitch` API usage and helps simplify case expressions.

## Risks
The auto-parameter branch intentionally has no fix-it because deduced types can vary by value category and API behavior. Macro template argument locations suppress removals. Mismatched lambda and case types are ignored.

## Test/Build Signals
Build signal is LLVM module compilation. Tests should cover redundant `<T>`, `template Case<T>`, macro arguments, auto lambda parameters, pointer/reference lambda types, and mismatched types.

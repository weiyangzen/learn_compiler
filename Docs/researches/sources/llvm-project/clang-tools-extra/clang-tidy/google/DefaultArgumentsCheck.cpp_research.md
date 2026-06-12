# Research: sources/llvm-project/clang-tools-extra/clang-tidy/google/DefaultArgumentsCheck.cpp

## Purpose
Provides implementation for `DefaultArgumentsCheck` in the Google style clang-tidy area.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `DefaultArgumentsCheck`, `DefaultArgumentsCheck::registerMatchers`, `DefaultArgumentsCheck::check`; matcher bindings: `Decl`; diagnostics include: `default arguments on virtual or override methods are prohibited`; language gate: C++.

## Control Flow
Clang-tidy calls `registerMatchers`, `check` during the check lifecycle; bound nodes are read from `MatchResult` in `check`.

## Dependencies
includes `"DefaultArgumentsCheck.h"`, `"clang/AST/ASTContext.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`; namespace context `clang::tidy::google`; Clang AST matcher engine.

## Integration Points
Compiled with the paired header `DefaultArgumentsCheck.h` and registered through the owning `google` clang-tidy module.

## Risks
diagnostics depend on expected bound-node combinations.

## Test/Build Signals
successful compilation in the `google` clang-tidy module; lit tests asserting expected diagnostics for each matcher binding; language-mode gating checks.

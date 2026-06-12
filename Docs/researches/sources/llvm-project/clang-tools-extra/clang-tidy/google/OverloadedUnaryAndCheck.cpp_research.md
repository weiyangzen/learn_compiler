# Research: sources/llvm-project/clang-tools-extra/clang-tidy/google/OverloadedUnaryAndCheck.cpp

## Purpose
Provides implementation for `OverloadedUnaryAndCheck` in the Google style clang-tidy area.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `OverloadedUnaryAndCheck`, `OverloadedUnaryAndCheck::registerMatchers`, `OverloadedUnaryAndCheck::check`; matcher bindings: `overload`; diagnostics include: `do not overload unary operator&, it is dangerous.`; language gate: C++.

## Control Flow
Clang-tidy calls `registerMatchers`, `check` during the check lifecycle; bound nodes are read from `MatchResult` in `check`.

## Dependencies
includes `"OverloadedUnaryAndCheck.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`, `"clang/ASTMatchers/ASTMatchers.h"`; namespace context `clang::tidy::google::runtime`; Clang AST matcher engine.

## Integration Points
Compiled with the paired header `OverloadedUnaryAndCheck.h` and registered through the owning `google` clang-tidy module.

## Risks
diagnostics depend on expected bound-node combinations.

## Test/Build Signals
successful compilation in the `google` clang-tidy module; lit tests asserting expected diagnostics for each matcher binding; language-mode gating checks.

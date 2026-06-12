# Research: sources/llvm-project/clang-tools-extra/clang-tidy/fuchsia/TrailingReturnCheck.cpp

## Purpose
Provides implementation for `TrailingReturnCheck` in the Fuchsia platform clang-tidy area.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `TrailingReturnCheck`, `TrailingReturnCheck::registerMatchers`, `TrailingReturnCheck::check`; matcher bindings: `decl`; diagnostics include: `a trailing return type is disallowed for this function declaration`; language gate: C++11.

## Control Flow
Clang-tidy calls `registerMatchers`, `check` during the check lifecycle; bound nodes are read from `MatchResult` in `check`.

## Dependencies
includes `"TrailingReturnCheck.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`, `"clang/ASTMatchers/ASTMatchersInternal.h"`; namespace context `clang::tidy::fuchsia`; Clang AST matcher engine.

## Integration Points
Compiled with the paired header `TrailingReturnCheck.h` and registered through the owning `fuchsia` clang-tidy module.

## Risks
diagnostics depend on expected bound-node combinations.

## Test/Build Signals
successful compilation in the `fuchsia` clang-tidy module; lit tests asserting expected diagnostics for each matcher binding; language-mode gating checks.

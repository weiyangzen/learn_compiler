# Research: sources/llvm-project/clang-tools-extra/clang-tidy/fuchsia/VirtualInheritanceCheck.cpp

## Purpose
Provides implementation for `VirtualInheritanceCheck` in the Fuchsia platform clang-tidy area.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `VirtualInheritanceCheck`, `hasDirectVirtualBaseClass`, `VirtualInheritanceCheck::registerMatchers`, `VirtualInheritanceCheck::check`; matcher bindings: `decl`; diagnostics include: `direct virtual inheritance is disallowed`; language gate: C++.

## Control Flow
Clang-tidy calls `registerMatchers`, `check` during the check lifecycle; bound nodes are read from `MatchResult` in `check`.

## Dependencies
includes `"VirtualInheritanceCheck.h"`, `"clang/AST/ASTContext.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`; namespace context `clang::tidy::fuchsia`; Clang AST matcher engine.

## Integration Points
Compiled with the paired header `VirtualInheritanceCheck.h` and registered through the owning `fuchsia` clang-tidy module.

## Risks
diagnostics depend on expected bound-node combinations.

## Test/Build Signals
successful compilation in the `fuchsia` clang-tidy module; lit tests asserting expected diagnostics for each matcher binding; language-mode gating checks.

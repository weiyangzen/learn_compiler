# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/ProBoundsArrayToPointerDecayCheck.cpp

## Purpose
Provides implementation for `ProBoundsArrayToPointerDecayCheck` in the C++ Core Guidelines clang-tidy area.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `ProBoundsArrayToPointerDecayCheck`, `hasRangeBeginEndStmt`, `isInsideOfRangeBeginEndStmt`, `hasParentIgnoringImpCasts`, `ProBoundsArrayToPointerDecayCheck::registerMatchers`, `ProBoundsArrayToPointerDecayCheck::check`; matcher bindings: `cast`; diagnostics include: `do not implicitly decay an array into a`; language gate: C++.

## Control Flow
Clang-tidy calls `registerMatchers`, `check` during the check lifecycle; bound nodes are read from `MatchResult` in `check`.

## Dependencies
includes `"ProBoundsArrayToPointerDecayCheck.h"`, `"clang/AST/ASTContext.h"`, `"clang/AST/ParentMapContext.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`, `"clang/ASTMatchers/ASTMatchers.h"`; namespace context `clang::tidy::cppcoreguidelines`; Clang AST matcher engine.

## Integration Points
Compiled with the paired header `ProBoundsArrayToPointerDecayCheck.h` and registered through the owning `cppcoreguidelines` clang-tidy module.

## Risks
diagnostics depend on expected bound-node combinations.

## Test/Build Signals
successful compilation in the `cppcoreguidelines` clang-tidy module; lit tests asserting expected diagnostics for each matcher binding; language-mode gating checks.

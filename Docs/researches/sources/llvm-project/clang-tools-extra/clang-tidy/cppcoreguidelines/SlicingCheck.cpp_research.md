# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/SlicingCheck.cpp

## Purpose
Provides implementation for `SlicingCheck` in the C++ Core Guidelines clang-tidy area.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `B`, `A`, `SlicingCheck`, `SlicingCheck::registerMatchers`, `SlicingCheck::diagnoseSlicedOverriddenMethods`, `SlicingCheck::check`; matcher bindings: `BaseDecl`, `DerivedDecl`, `Call`; diagnostics include: `slicing object from type %0 to %1 discards override %2`; `slicing object from type %0 to %1 discards`; language gate: C++.

## Control Flow
Clang-tidy calls `registerMatchers`, `check` during the check lifecycle; bound nodes are read from `MatchResult` in `check`.

## Dependencies
includes `"SlicingCheck.h"`, `"clang/AST/ASTContext.h"`, `"clang/AST/RecordLayout.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`, `"clang/ASTMatchers/ASTMatchers.h"`; namespace context `clang::tidy::cppcoreguidelines`; Clang AST matcher engine.

## Integration Points
Compiled with the paired header `SlicingCheck.h` and registered through the owning `cppcoreguidelines` clang-tidy module.

## Risks
source comments identify known incomplete behavior; diagnostics depend on expected bound-node combinations.

## Test/Build Signals
successful compilation in the `cppcoreguidelines` clang-tidy module; lit tests asserting expected diagnostics for each matcher binding; language-mode gating checks.

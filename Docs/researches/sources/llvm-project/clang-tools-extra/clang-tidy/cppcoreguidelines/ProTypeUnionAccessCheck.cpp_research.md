# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/ProTypeUnionAccessCheck.cpp

## Purpose
Provides implementation for `ProTypeUnionAccessCheck` in the C++ Core Guidelines clang-tidy area.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `ProTypeUnionAccessCheck`, `ProTypeUnionAccessCheck::registerMatchers`, `ProTypeUnionAccessCheck::check`; matcher bindings: `expr`; diagnostics include: `do not access members of unions; consider using (boost::)variant`; language gate: C++.

## Control Flow
Clang-tidy calls `registerMatchers`, `check` during the check lifecycle; bound nodes are read from `MatchResult` in `check`.

## Dependencies
includes `"ProTypeUnionAccessCheck.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`; namespace context `clang::tidy::cppcoreguidelines`; Clang AST matcher engine.

## Integration Points
Compiled with the paired header `ProTypeUnionAccessCheck.h` and registered through the owning `cppcoreguidelines` clang-tidy module.

## Risks
diagnostics depend on expected bound-node combinations.

## Test/Build Signals
successful compilation in the `cppcoreguidelines` clang-tidy module; lit tests asserting expected diagnostics for each matcher binding; language-mode gating checks.

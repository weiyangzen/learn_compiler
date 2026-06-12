# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/ProTypeConstCastCheck.cpp

## Purpose
Provides implementation for `ProTypeConstCastCheck` in the C++ Core Guidelines clang-tidy area.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `ProTypeConstCastCheck`, `ProTypeConstCastCheck::ProTypeConstCastCheck`, `ProTypeConstCastCheck::storeOptions`, `ProTypeConstCastCheck::registerMatchers`, `ProTypeConstCastCheck::check`; options: `StrictMode`; matcher bindings: `cast`; diagnostics include: `do not use const_cast`; `do not use const_cast to remove%select{| const}0%select{|`; language gate: C++.

## Control Flow
Clang-tidy calls `storeOptions`, `registerMatchers`, `check` during the check lifecycle; bound nodes are read from `MatchResult` in `check`.

## Dependencies
includes `"ProTypeConstCastCheck.h"`, `"clang/AST/ASTContext.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`; namespace context `clang::tidy::cppcoreguidelines`; Clang AST matcher engine.

## Integration Points
Compiled with the paired header `ProTypeConstCastCheck.h` and registered through the owning `cppcoreguidelines` clang-tidy module. Option names here are user-visible clang-tidy configuration keys.

## Risks
diagnostics depend on expected bound-node combinations.

## Test/Build Signals
successful compilation in the `cppcoreguidelines` clang-tidy module; lit tests asserting expected diagnostics for each matcher binding; option round-trip and behavior tests for `StrictMode`; language-mode gating checks.

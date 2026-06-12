# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/ProBoundsPointerArithmeticCheck.cpp

## Purpose
Provides implementation for `ProBoundsPointerArithmeticCheck` in the C++ Core Guidelines clang-tidy area.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `ProBoundsPointerArithmeticCheck`, `ProBoundsPointerArithmeticCheck::ProBoundsPointerArithmeticCheck`, `ProBoundsPointerArithmeticCheck::storeOptions`, `ProBoundsPointerArithmeticCheck::registerMatchers`, `ProBoundsPointerArithmeticCheck::check`; options: `AllowIncrementDecrementOperators`; matcher bindings: `expr`; diagnostics include: `do not use pointer arithmetic`; language gate: C++.

## Control Flow
Clang-tidy calls `storeOptions`, `registerMatchers`, `check` during the check lifecycle; bound nodes are read from `MatchResult` in `check`.

## Dependencies
includes `"ProBoundsPointerArithmeticCheck.h"`, `"clang/AST/ASTContext.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`; namespace context `clang::tidy::cppcoreguidelines`; Clang AST matcher engine.

## Integration Points
Compiled with the paired header `ProBoundsPointerArithmeticCheck.h` and registered through the owning `cppcoreguidelines` clang-tidy module. Option names here are user-visible clang-tidy configuration keys.

## Risks
diagnostics depend on expected bound-node combinations.

## Test/Build Signals
successful compilation in the `cppcoreguidelines` clang-tidy module; lit tests asserting expected diagnostics for each matcher binding; option round-trip and behavior tests for `AllowIncrementDecrementOperators`; language-mode gating checks.

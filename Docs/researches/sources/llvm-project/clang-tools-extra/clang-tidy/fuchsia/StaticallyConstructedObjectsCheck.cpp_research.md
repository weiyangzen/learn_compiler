# Research: sources/llvm-project/clang-tools-extra/clang-tidy/fuchsia/StaticallyConstructedObjectsCheck.cpp

## Purpose
Provides implementation for `StaticallyConstructedObjectsCheck` in the Fuchsia platform clang-tidy area.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `StaticallyConstructedObjectsCheck`, `isConstantInitializer`, `isGlobalStatic`, `StaticallyConstructedObjectsCheck::registerMatchers`, `StaticallyConstructedObjectsCheck::check`; matcher bindings: `decl`; diagnostics include: `static objects are disallowed; if possible, use a`; language gate: C++11.

## Control Flow
Clang-tidy calls `registerMatchers`, `check` during the check lifecycle; bound nodes are read from `MatchResult` in `check`.

## Dependencies
includes `"StaticallyConstructedObjectsCheck.h"`; namespace context `clang::tidy::fuchsia`.

## Integration Points
Compiled with the paired header `StaticallyConstructedObjectsCheck.h` and registered through the owning `fuchsia` clang-tidy module.

## Risks
diagnostics depend on expected bound-node combinations.

## Test/Build Signals
successful compilation in the `fuchsia` clang-tidy module; lit tests asserting expected diagnostics for each matcher binding; language-mode gating checks.

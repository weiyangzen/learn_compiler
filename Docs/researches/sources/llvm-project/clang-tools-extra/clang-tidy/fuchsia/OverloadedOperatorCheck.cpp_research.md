# Research: sources/llvm-project/clang-tools-extra/clang-tidy/fuchsia/OverloadedOperatorCheck.cpp

## Purpose
Provides implementation for `OverloadedOperatorCheck` in the Fuchsia platform clang-tidy area.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `OverloadedOperatorCheck`, `isFuchsiaOverloadedOperator`, `OverloadedOperatorCheck::registerMatchers`, `OverloadedOperatorCheck::check`; matcher bindings: `decl`; diagnostics include: `overloading %0 is disallowed`; language gate: C++.

## Control Flow
Clang-tidy calls `registerMatchers`, `check` during the check lifecycle; bound nodes are read from `MatchResult` in `check`.

## Dependencies
includes `"OverloadedOperatorCheck.h"`; namespace context `clang::tidy::fuchsia`.

## Integration Points
Compiled with the paired header `OverloadedOperatorCheck.h` and registered through the owning `fuchsia` clang-tidy module.

## Risks
diagnostics depend on expected bound-node combinations.

## Test/Build Signals
successful compilation in the `fuchsia` clang-tidy module; lit tests asserting expected diagnostics for each matcher binding; language-mode gating checks.

# Research: sources/llvm-project/clang-tools-extra/clang-tidy/fuchsia/DefaultArgumentsCallsCheck.cpp

## Purpose
Provides implementation for `DefaultArgumentsCallsCheck` in the Fuchsia platform clang-tidy area.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `DefaultArgumentsCallsCheck`, `DefaultArgumentsCallsCheck::registerMatchers`, `DefaultArgumentsCallsCheck::check`; matcher bindings: `stmt`; diagnostics include: `calling a function that uses a default argument is disallowed`; `default parameter was declared here`; language gate: C++.

## Control Flow
Clang-tidy calls `registerMatchers`, `check` during the check lifecycle; bound nodes are read from `MatchResult` in `check`.

## Dependencies
includes `"DefaultArgumentsCallsCheck.h"`; namespace context `clang::tidy::fuchsia`.

## Integration Points
Compiled with the paired header `DefaultArgumentsCallsCheck.h` and registered through the owning `fuchsia` clang-tidy module.

## Risks
diagnostics depend on expected bound-node combinations.

## Test/Build Signals
successful compilation in the `fuchsia` clang-tidy module; lit tests asserting expected diagnostics for each matcher binding; language-mode gating checks.

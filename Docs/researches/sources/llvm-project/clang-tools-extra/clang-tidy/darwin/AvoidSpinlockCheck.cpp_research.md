# Research: sources/llvm-project/clang-tools-extra/clang-tidy/darwin/AvoidSpinlockCheck.cpp

## Purpose
Provides implementation for `AvoidSpinlockCheck` in the Darwin-specific clang-tidy area.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `AvoidSpinlockCheck`, `AvoidSpinlockCheck::registerMatchers`, `AvoidSpinlockCheck::check`; matcher bindings: `spinlock`; diagnostics include: `use os_unfair_lock_lock() or dispatch queue APIs instead of the`.

## Control Flow
Clang-tidy calls `registerMatchers`, `check` during the check lifecycle; bound nodes are read from `MatchResult` in `check`.

## Dependencies
includes `"AvoidSpinlockCheck.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`; namespace context `clang::tidy::darwin`; Clang AST matcher engine.

## Integration Points
Compiled with the paired header `AvoidSpinlockCheck.h` and registered through the owning `darwin` clang-tidy module.

## Risks
diagnostics depend on expected bound-node combinations.

## Test/Build Signals
successful compilation in the `darwin` clang-tidy module; lit tests asserting expected diagnostics for each matcher binding.

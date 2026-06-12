# Research: sources/llvm-project/clang-tools-extra/clang-tidy/fuchsia/TemporaryObjectsCheck.cpp

## Purpose
Provides implementation for `TemporaryObjectsCheck` in the Fuchsia platform clang-tidy area.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `TemporaryObjectsCheck`, `matchesAnyName`, `TemporaryObjectsCheck::TemporaryObjectsCheck`, `TemporaryObjectsCheck::registerMatchers`, `TemporaryObjectsCheck::check`, `TemporaryObjectsCheck::storeOptions`; options: `Names`; matcher bindings: `temps`; diagnostics include: `creating a temporary object of type %q0 is prohibited`; language gate: C++.

## Control Flow
Clang-tidy calls `storeOptions`, `registerMatchers`, `check` during the check lifecycle; bound nodes are read from `MatchResult` in `check`.

## Dependencies
includes `"TemporaryObjectsCheck.h"`, `"../utils/CheckUtils.h"`, `"../utils/OptionsUtils.h"`, `"clang/AST/ASTContext.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`, `"llvm/ADT/STLExtras.h"`, `<string>`; namespace context `clang::tidy::fuchsia`; Clang AST matcher engine.

## Integration Points
Compiled with the paired header `TemporaryObjectsCheck.h` and registered through the owning `fuchsia` clang-tidy module. Option names here are user-visible clang-tidy configuration keys.

## Risks
diagnostics depend on expected bound-node combinations.

## Test/Build Signals
successful compilation in the `fuchsia` clang-tidy module; lit tests asserting expected diagnostics for each matcher binding; option round-trip and behavior tests for `Names`; language-mode gating checks.

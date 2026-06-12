# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/ProTypeStaticCastDowncastCheck.cpp

## Purpose
Provides implementation for `ProTypeStaticCastDowncastCheck` in the C++ Core Guidelines clang-tidy area.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `ProTypeStaticCastDowncastCheck`, `ProTypeStaticCastDowncastCheck::ProTypeStaticCastDowncastCheck`, `ProTypeStaticCastDowncastCheck::storeOptions`, `ProTypeStaticCastDowncastCheck::registerMatchers`, `ProTypeStaticCastDowncastCheck::check`; options: `StrictMode`; matcher bindings: `cast`; diagnostics include: `do not use static_cast to downcast from a base to a derived class;`; `do not use static_cast to downcast from a base to a derived class`; language gate: C++.

## Control Flow
Clang-tidy calls `storeOptions`, `registerMatchers`, `check` during the check lifecycle; bound nodes are read from `MatchResult` in `check`; diagnostics may attach fix-it edits.

## Dependencies
includes `"ProTypeStaticCastDowncastCheck.h"`, `"clang/AST/ASTContext.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`; namespace context `clang::tidy::cppcoreguidelines`; Clang AST matcher engine.

## Integration Points
Compiled with the paired header `ProTypeStaticCastDowncastCheck.h` and registered through the owning `cppcoreguidelines` clang-tidy module. Option names here are user-visible clang-tidy configuration keys.

## Risks
fix-it ranges depend on exact token locations and can be unsafe in macros or unusual formatting; diagnostics depend on expected bound-node combinations.

## Test/Build Signals
successful compilation in the `cppcoreguidelines` clang-tidy module; lit tests asserting expected diagnostics for each matcher binding; option round-trip and behavior tests for `StrictMode`; fix-it output checks, including macro/no-fix cases; language-mode gating checks.

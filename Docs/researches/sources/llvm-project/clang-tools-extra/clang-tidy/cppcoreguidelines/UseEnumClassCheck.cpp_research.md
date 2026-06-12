# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/UseEnumClassCheck.cpp

## Purpose
Provides implementation for `UseEnumClassCheck` in the C++ Core Guidelines clang-tidy area.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `UseEnumClassCheck`, `UseEnumClassCheck::UseEnumClassCheck`, `UseEnumClassCheck::storeOptions`, `UseEnumClassCheck::registerMatchers`, `UseEnumClassCheck::check`; options: `IgnoreUnscopedEnumsInClasses`, `IgnoreMacros`; matcher bindings: `unscoped_enum`; diagnostics include: `enum %0 is unscoped, use 'enum class' instead`; language gate: C++11.

## Control Flow
Clang-tidy calls `storeOptions`, `registerMatchers`, `check` during the check lifecycle; bound nodes are read from `MatchResult` in `check`.

## Dependencies
includes `"UseEnumClassCheck.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`; namespace context `clang::tidy::cppcoreguidelines`; Clang AST matcher engine.

## Integration Points
Compiled with the paired header `UseEnumClassCheck.h` and registered through the owning `cppcoreguidelines` clang-tidy module. Option names here are user-visible clang-tidy configuration keys.

## Risks
macro handling is a false-positive/false-negative boundary; diagnostics depend on expected bound-node combinations.

## Test/Build Signals
successful compilation in the `cppcoreguidelines` clang-tidy module; lit tests asserting expected diagnostics for each matcher binding; option round-trip and behavior tests for `IgnoreUnscopedEnumsInClasses`, `IgnoreMacros`; language-mode gating checks.

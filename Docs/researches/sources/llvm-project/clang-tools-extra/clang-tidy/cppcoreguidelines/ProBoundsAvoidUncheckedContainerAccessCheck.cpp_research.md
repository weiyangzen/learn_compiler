# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/ProBoundsAvoidUncheckedContainerAccessCheck.cpp

## Purpose
Provides implementation for `ProBoundsAvoidUncheckedContainerAccessCheck` in the C++ Core Guidelines clang-tidy area.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `ProBoundsAvoidUncheckedContainerAccessCheck`, `OptionEnumMapping`, `FixModes`, `ProBoundsAvoidUncheckedContainerAccessCheck::storeOptions`, `ProBoundsAvoidUncheckedContainerAccessCheck::registerMatchers`, `ProBoundsAvoidUncheckedContainerAccessCheck::check`; options: `ExcludeClasses`, `FixMode`, `FixFunction`, `FixFunctionEmptyArgs`; matcher bindings: `operator`, `caller`; diagnostics include: `possibly unsafe 'operator[]', consider bounds-safe alternatives`; `possibly unsafe 'operator[]', consider`; `viable 'at()' is defined here`; `possibly unsafe 'operator[]'%select{, use safe`; `possibly unsafe 'operator[]', use safe function '%0()' instead`; language gate: C++.

## Control Flow
Clang-tidy calls `storeOptions`, `registerMatchers`, `check` during the check lifecycle; bound nodes are read from `MatchResult` in `check`; diagnostics may attach fix-it edits.

## Dependencies
includes `"ProBoundsAvoidUncheckedContainerAccessCheck.h"`, `"../utils/Matchers.h"`, `"../utils/OptionsUtils.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`, `"llvm/ADT/StringRef.h"`; namespace context `clang::tidy::cppcoreguidelines`, `clang::tidy`; Clang AST matcher engine.

## Integration Points
Compiled with the paired header `ProBoundsAvoidUncheckedContainerAccessCheck.h` and registered through the owning `cppcoreguidelines` clang-tidy module. Option names here are user-visible clang-tidy configuration keys.

## Risks
fix-it ranges depend on exact token locations and can be unsafe in macros or unusual formatting; source comments identify known incomplete behavior; diagnostics depend on expected bound-node combinations.

## Test/Build Signals
successful compilation in the `cppcoreguidelines` clang-tidy module; lit tests asserting expected diagnostics for each matcher binding; option round-trip and behavior tests for `ExcludeClasses`, `FixMode`, `FixFunction`, `FixFunctionEmptyArgs`; fix-it output checks, including macro/no-fix cases; language-mode gating checks.

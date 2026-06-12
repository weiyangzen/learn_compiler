# Research: sources/llvm-project/clang-tools-extra/clang-tidy/google/FunctionNamingCheck.cpp

## Purpose
Provides implementation for `FunctionNamingCheck` in the Google style clang-tidy area.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `FunctionNamingCheck`, `FunctionNamingCheck::registerMatchers`, `FunctionNamingCheck::check`; matcher bindings: `function`; diagnostics include: `%select{static function|function in global namespace}1 named %0 must`; language gate: Objective-C.

## Control Flow
Clang-tidy calls `registerMatchers`, `check` during the check lifecycle; bound nodes are read from `MatchResult` in `check`; diagnostics may attach fix-it edits.

## Dependencies
includes `"FunctionNamingCheck.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`, `"llvm/Support/Regex.h"`; namespace context `clang::tidy::google::objc`; Clang AST matcher engine.

## Integration Points
Compiled with the paired header `FunctionNamingCheck.h` and registered through the owning `google` clang-tidy module.

## Risks
fix-it ranges depend on exact token locations and can be unsafe in macros or unusual formatting; diagnostics depend on expected bound-node combinations.

## Test/Build Signals
successful compilation in the `google` clang-tidy module; lit tests asserting expected diagnostics for each matcher binding; fix-it output checks, including macro/no-fix cases; language-mode gating checks.

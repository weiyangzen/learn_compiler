# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/RvalueReferenceParamNotMovedCheck.cpp

## Purpose
Provides implementation for `RvalueReferenceParamNotMovedCheck` in the C++ Core Guidelines clang-tidy area.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `RvalueReferenceParamNotMovedCheck`, `valueCapturesVar`, `RvalueReferenceParamNotMovedCheck::registerMatchers`, `RvalueReferenceParamNotMovedCheck::check`, `RvalueReferenceParamNotMovedCheck::RvalueReferenceParamNotMovedCheck`, `RvalueReferenceParamNotMovedCheck::storeOptions`; options: `AllowPartialMove`, `IgnoreUnnamedParams`, `IgnoreNonDeducedTemplateTypes`, `MoveFunction`; matcher bindings: `ref`, `move-call`, `param`, `template-type`, `func`; diagnostics include: `rvalue reference parameter %0 is never moved from`; language gate: C++11.

## Control Flow
Clang-tidy calls `storeOptions`, `registerMatchers`, `check` during the check lifecycle; bound nodes are read from `MatchResult` in `check`.

## Dependencies
includes `"RvalueReferenceParamNotMovedCheck.h"`, `"../utils/Matchers.h"`, `"clang/AST/ASTContext.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`; namespace context `clang::tidy::cppcoreguidelines`; Clang AST matcher engine.

## Integration Points
Compiled with the paired header `RvalueReferenceParamNotMovedCheck.h` and registered through the owning `cppcoreguidelines` clang-tidy module. Option names here are user-visible clang-tidy configuration keys.

## Risks
template instantiation handling can suppress or duplicate diagnostics; diagnostics depend on expected bound-node combinations.

## Test/Build Signals
successful compilation in the `cppcoreguidelines` clang-tidy module; lit tests asserting expected diagnostics for each matcher binding; option round-trip and behavior tests for `AllowPartialMove`, `IgnoreUnnamedParams`, `IgnoreNonDeducedTemplateTypes`, `MoveFunction`; language-mode gating checks.

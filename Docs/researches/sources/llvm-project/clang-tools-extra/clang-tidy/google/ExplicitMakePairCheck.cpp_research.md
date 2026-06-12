# Research: sources/llvm-project/clang-tools-extra/clang-tidy/google/ExplicitMakePairCheck.cpp

## Purpose
Provides implementation for `ExplicitMakePairCheck` in the Google style clang-tidy area.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `ExplicitMakePairCheck`, `hasExplicitTemplateArgs`, `ExplicitMakePairCheck::registerMatchers`, `ExplicitMakePairCheck::check`; matcher bindings: `declref`, `call`; diagnostics include: `for C++11-compatibility, use pair directly`; `for C++11-compatibility, omit template arguments from make_pair`; language gate: C++.

## Control Flow
Clang-tidy calls `registerMatchers`, `check` during the check lifecycle; bound nodes are read from `MatchResult` in `check`; diagnostics may attach fix-it edits.

## Dependencies
includes `"ExplicitMakePairCheck.h"`, `"clang/AST/ASTContext.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`, `"clang/ASTMatchers/ASTMatchers.h"`; namespace context `clang`, `tidy::google::build`; Clang AST matcher engine.

## Integration Points
Compiled with the paired header `ExplicitMakePairCheck.h` and registered through the owning `google` clang-tidy module.

## Risks
fix-it ranges depend on exact token locations and can be unsafe in macros or unusual formatting; template instantiation handling can suppress or duplicate diagnostics; diagnostics depend on expected bound-node combinations.

## Test/Build Signals
successful compilation in the `google` clang-tidy module; lit tests asserting expected diagnostics for each matcher binding; fix-it output checks, including macro/no-fix cases; language-mode gating checks.

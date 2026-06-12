# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/PreferMemberInitializerCheck.cpp

## Purpose
Provides implementation for `PreferMemberInitializerCheck` in the C++ Core Guidelines clang-tidy area.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `AssignedLevel`, `PreferMemberInitializerCheck`, `AssignmentPair`, `indexNotLessThan`, `PreferMemberInitializerCheck::PreferMemberInitializerCheck`, `PreferMemberInitializerCheck::registerMatchers`, `PreferMemberInitializerCheck::check`; matcher bindings: `ctor`; diagnostics include: `%0 should be initialized in a member`; language gate: C++.

## Control Flow
Clang-tidy calls `registerMatchers`, `check` during the check lifecycle; bound nodes are read from `MatchResult` in `check`; diagnostics may attach fix-it edits.

## Dependencies
includes `"PreferMemberInitializerCheck.h"`, `"../utils/LexerUtils.h"`, `"clang/AST/ASTContext.h"`, `"clang/AST/Decl.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`, `"llvm/ADT/DenseMap.h"`; namespace context `clang::tidy::cppcoreguidelines`; Clang AST matcher engine; source-manager/lexer APIs.

## Integration Points
Compiled with the paired header `PreferMemberInitializerCheck.h` and registered through the owning `cppcoreguidelines` clang-tidy module.

## Risks
fix-it ranges depend on exact token locations and can be unsafe in macros or unusual formatting; macro handling is a false-positive/false-negative boundary; template instantiation handling can suppress or duplicate diagnostics; source comments identify known incomplete behavior; diagnostics depend on expected bound-node combinations.

## Test/Build Signals
successful compilation in the `cppcoreguidelines` clang-tidy module; lit tests asserting expected diagnostics for each matcher binding; fix-it output checks, including macro/no-fix cases; language-mode gating checks.

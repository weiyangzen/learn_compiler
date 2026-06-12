# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/ProTypeCstyleCastCheck.cpp

## Purpose
Provides implementation for `ProTypeCstyleCastCheck` in the C++ Core Guidelines clang-tidy area.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `ProTypeCstyleCastCheck`, `ProTypeCstyleCastCheck::registerMatchers`, `ProTypeCstyleCastCheck::check`; matcher bindings: `cast`; diagnostics include: `do not use C-style cast to convert between unrelated types`; `do not use C-style cast to downcast from a base to a derived class;`; `do not use C-style cast to downcast from a base to a derived class`; `do not use C-style cast to cast away constness`; language gate: C++.

## Control Flow
Clang-tidy calls `registerMatchers`, `check` during the check lifecycle; bound nodes are read from `MatchResult` in `check`; diagnostics may attach fix-it edits.

## Dependencies
includes `"ProTypeCstyleCastCheck.h"`, `"clang/AST/ASTContext.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`, `"clang/Lex/Lexer.h"`; namespace context `clang::tidy::cppcoreguidelines`; Clang AST matcher engine; source-manager/lexer APIs.

## Integration Points
Compiled with the paired header `ProTypeCstyleCastCheck.h` and registered through the owning `cppcoreguidelines` clang-tidy module.

## Risks
fix-it ranges depend on exact token locations and can be unsafe in macros or unusual formatting; template instantiation handling can suppress or duplicate diagnostics; diagnostics depend on expected bound-node combinations.

## Test/Build Signals
successful compilation in the `cppcoreguidelines` clang-tidy module; lit tests asserting expected diagnostics for each matcher binding; fix-it output checks, including macro/no-fix cases; language-mode gating checks.

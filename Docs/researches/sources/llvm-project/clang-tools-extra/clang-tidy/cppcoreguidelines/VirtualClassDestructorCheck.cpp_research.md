# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/VirtualClassDestructorCheck.cpp

## Purpose
Provides implementation for `VirtualClassDestructorCheck` in the C++ Core Guidelines clang-tidy area.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `VirtualClassDestructorCheck`, `hasPublicVirtualOrProtectedNonVirtualDestructor`, `VirtualClassDestructorCheck::registerMatchers`, `VirtualClassDestructorCheck::check`; matcher bindings: `ProblematicClassOrStruct`; diagnostics include: `destructor of %0 is private and prevents using the type`; `destructor of %0 is %select{public and non-virtual|protected and`; `make it %select{public and virtual|protected and non-virtual}0`; language gate: C++.

## Control Flow
Clang-tidy calls `registerMatchers`, `check` during the check lifecycle; bound nodes are read from `MatchResult` in `check`; diagnostics may attach fix-it edits.

## Dependencies
includes `"VirtualClassDestructorCheck.h"`, `"../utils/LexerUtils.h"`, `"clang/AST/ASTContext.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`, `"clang/Lex/Lexer.h"`, `<optional>`, `<string>`; namespace context `clang::tidy::cppcoreguidelines`; Clang AST matcher engine; source-manager/lexer APIs.

## Integration Points
Compiled with the paired header `VirtualClassDestructorCheck.h` and registered through the owning `cppcoreguidelines` clang-tidy module.

## Risks
fix-it ranges depend on exact token locations and can be unsafe in macros or unusual formatting; macro handling is a false-positive/false-negative boundary; diagnostics depend on expected bound-node combinations.

## Test/Build Signals
successful compilation in the `cppcoreguidelines` clang-tidy module; lit tests asserting expected diagnostics for each matcher binding; fix-it output checks, including macro/no-fix cases; language-mode gating checks.

# Research: sources/llvm-project/clang-tools-extra/clang-tidy/google/GlobalVariableDeclarationCheck.cpp

## Purpose
Provides implementation for `GlobalVariableDeclarationCheck` in the Google style clang-tidy area.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `GlobalVariableDeclarationCheck`, `isLocalVariable`, `GlobalVariableDeclarationCheck::registerMatchers`, `GlobalVariableDeclarationCheck::check`; matcher bindings: `global_var`, `global_const`; diagnostics include: `non-const global variable '%0' must have a name which starts with`; `const global variable '%0' must have a name which starts with`; language gate: Objective-C.

## Control Flow
Clang-tidy calls `registerMatchers`, `check` during the check lifecycle; bound nodes are read from `MatchResult` in `check`; diagnostics may attach fix-it edits.

## Dependencies
includes `"GlobalVariableDeclarationCheck.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`, `"llvm/ADT/StringExtras.h"`, `"llvm/ADT/StringRef.h"`, `<string>`; namespace context `clang::tidy::google::objc`; Clang AST matcher engine.

## Integration Points
Compiled with the paired header `GlobalVariableDeclarationCheck.h` and registered through the owning `google` clang-tidy module.

## Risks
fix-it ranges depend on exact token locations and can be unsafe in macros or unusual formatting; diagnostics depend on expected bound-node combinations.

## Test/Build Signals
successful compilation in the `google` clang-tidy module; lit tests asserting expected diagnostics for each matcher binding; fix-it output checks, including macro/no-fix cases; language-mode gating checks.

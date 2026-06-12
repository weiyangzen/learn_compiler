# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/ProTypeVarargCheck.cpp

## Purpose
Provides implementation for `ProTypeVarargCheck` in the C++ Core Guidelines clang-tidy area.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `VaArgPPCallbacks`, `ProTypeVarargCheck`, `isVAList`, `hasOriginalType`, `ProTypeVarargCheck::registerMatchers`, `ProTypeVarargCheck::registerPPCallbacks`, `ProTypeVarargCheck::check`; matcher bindings: `va_use`, `callvararg`, `va_list`; diagnostics include: `do not call c-style vararg functions`; `do not declare variables of type va_list;`; language gate: C++.

## Control Flow
Clang-tidy calls `registerPPCallbacks`, `registerMatchers`, `check` during the check lifecycle; bound nodes are read from `MatchResult` in `check`; preprocessor callbacks supplement or replace AST matching.

## Dependencies
includes `"ProTypeVarargCheck.h"`, `"../utils/Matchers.h"`, `"clang/AST/ASTContext.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`, `"clang/ASTMatchers/ASTMatchers.h"`, `"clang/Basic/TargetInfo.h"`, `"clang/Lex/PPCallbacks.h"`, `"clang/Lex/Preprocessor.h"`, `"clang/Lex/Token.h"`; namespace context `clang::tidy::cppcoreguidelines`; Clang AST matcher engine; source-manager/lexer APIs; preprocessor callbacks.

## Integration Points
Compiled with the paired header `ProTypeVarargCheck.h` and registered through the owning `cppcoreguidelines` clang-tidy module.

## Risks
macro handling is a false-positive/false-negative boundary; source comments identify known incomplete behavior; diagnostics depend on expected bound-node combinations.

## Test/Build Signals
successful compilation in the `cppcoreguidelines` clang-tidy module; lit tests asserting expected diagnostics for each matcher binding; preprocessor callback tests using macro/comment input; language-mode gating checks.

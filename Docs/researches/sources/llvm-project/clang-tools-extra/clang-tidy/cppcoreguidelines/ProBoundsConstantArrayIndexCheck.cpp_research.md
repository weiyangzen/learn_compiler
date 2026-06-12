# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/ProBoundsConstantArrayIndexCheck.cpp

## Purpose
Provides implementation for `ProBoundsConstantArrayIndexCheck` in the C++ Core Guidelines clang-tidy area.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `ProBoundsConstantArrayIndexCheck`, `ProBoundsConstantArrayIndexCheck::ProBoundsConstantArrayIndexCheck`, `ProBoundsConstantArrayIndexCheck::storeOptions`, `ProBoundsConstantArrayIndexCheck::registerPPCallbacks`, `ProBoundsConstantArrayIndexCheck::registerMatchers`, `ProBoundsConstantArrayIndexCheck::check`; options: `GslHeader`, `IncludeStyle`; matcher bindings: `type`, `index`, `expr`; diagnostics include: `do not use array subscript when the index is`; `std::array<> index %0 is negative`; `std::array<> index %0 is past the end of the array`; language gate: C++.

## Control Flow
Clang-tidy calls `storeOptions`, `registerPPCallbacks`, `registerMatchers`, `check` during the check lifecycle; bound nodes are read from `MatchResult` in `check`; diagnostics may attach fix-it edits; preprocessor callbacks supplement or replace AST matching.

## Dependencies
includes `"ProBoundsConstantArrayIndexCheck.h"`, `"clang/AST/ASTContext.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`, `"clang/Frontend/CompilerInstance.h"`, `"clang/Lex/Preprocessor.h"`, `<optional>`; namespace context `clang::tidy::cppcoreguidelines`; Clang AST matcher engine; source-manager/lexer APIs; preprocessor callbacks.

## Integration Points
Compiled with the paired header `ProBoundsConstantArrayIndexCheck.h` and registered through the owning `cppcoreguidelines` clang-tidy module. Option names here are user-visible clang-tidy configuration keys.

## Risks
fix-it ranges depend on exact token locations and can be unsafe in macros or unusual formatting; template instantiation handling can suppress or duplicate diagnostics; diagnostics depend on expected bound-node combinations.

## Test/Build Signals
successful compilation in the `cppcoreguidelines` clang-tidy module; lit tests asserting expected diagnostics for each matcher binding; option round-trip and behavior tests for `GslHeader`, `IncludeStyle`; fix-it output checks, including macro/no-fix cases; preprocessor callback tests using macro/comment input; language-mode gating checks.

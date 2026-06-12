# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseStructuredBindingCheck.cpp

## Purpose
Implements a C++17 check that replaces pair decomposition patterns with structured bindings.

## Important APIs/Data Structures
Important structures include many bound-node names, custom sequence matchers for adjacent `VarDecl`s, `TransferType`, pair-type detection, macro/specifier filters, and `getTransferType`.

## Control Flow
`registerMatchers` recognizes `std::tie` assignment, pair variable followed by `.first`/`.second` declarations, and range-for loop pair variables. `check` validates transfer types and pair variable uses, then replaces the pair declaration or tie expression and removes redundant declarations.

## Dependencies
Depends on AST matchers, lexer token-end lookup, and `utils::decl_ref_expr::allDeclRefExprs`.

## Integration Points
Integrated as a C++17 modernize check. It accounts for C++20 lambda capture support for structured bindings.

## Risks
Risks include source-range fragility for adjacent declarations, false negatives for non-public pair-like types, lambda capture behavior before C++20, and semantic changes if the pair variable has extra uses.

## Test/Build Signals
Build signal is heavy use of custom AST matcher macros. Tests should cover tie, local pair, range-for, const/ref/value transfer combinations, macros, captures, and extra pair uses.

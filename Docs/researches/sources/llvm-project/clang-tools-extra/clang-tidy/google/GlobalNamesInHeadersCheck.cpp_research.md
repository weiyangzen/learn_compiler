# Research: sources/llvm-project/clang-tools-extra/clang-tidy/google/GlobalNamesInHeadersCheck.cpp

## Purpose
Provides implementation for `GlobalNamesInHeadersCheck` in the Google style clang-tidy area.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `GlobalNamesInHeadersCheck`, `GlobalNamesInHeadersCheck::GlobalNamesInHeadersCheck`, `GlobalNamesInHeadersCheck::registerMatchers`, `GlobalNamesInHeadersCheck::check`; matcher bindings: `using_decl`; diagnostics include: `using declarations in the global namespace in headers are prohibited`.

## Control Flow
Clang-tidy calls `registerMatchers`, `check` during the check lifecycle; bound nodes are read from `MatchResult` in `check`.

## Dependencies
includes `"GlobalNamesInHeadersCheck.h"`, `"../utils/FileExtensionsUtils.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`, `"clang/ASTMatchers/ASTMatchers.h"`, `"clang/Lex/Lexer.h"`; namespace context `clang::tidy::google::readability`; Clang AST matcher engine; source-manager/lexer APIs.

## Integration Points
Compiled with the paired header `GlobalNamesInHeadersCheck.h` and registered through the owning `google` clang-tidy module.

## Risks
macro handling is a false-positive/false-negative boundary; diagnostics depend on expected bound-node combinations.

## Test/Build Signals
successful compilation in the `google` clang-tidy module; lit tests asserting expected diagnostics for each matcher binding.

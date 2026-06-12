# Research: sources/llvm-project/clang-tools-extra/clang-tidy/google/FloatTypesCheck.cpp

## Purpose
Provides implementation for `FloatTypesCheck` in the Google style clang-tidy area.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `RuntimeFloatCheck`, `AST_POLYMORPHIC_SUPPORTED_TYPES`, `isLongDoubleType`, `isLongDoubleLiteral`, `RuntimeFloatCheck::registerMatchers`, `RuntimeFloatCheck::check`; matcher bindings: `longDoubleTypeLoc`, `longDoubleFloatLiteral`; diagnostics include: `%0 type is not portable and should not be used`; `%0 type from literal suffix 'L' is not portable`; language gate: C++ excluding Objective-C.

## Control Flow
Clang-tidy calls `registerMatchers`, `check` during the check lifecycle; bound nodes are read from `MatchResult` in `check`.

## Dependencies
includes `"FloatTypesCheck.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`, `"clang/Lex/Lexer.h"`; namespace context `clang`, `tidy::google::runtime`; Clang AST matcher engine; source-manager/lexer APIs.

## Integration Points
Compiled with the paired header `FloatTypesCheck.h` and registered through the owning `google` clang-tidy module.

## Risks
macro handling is a false-positive/false-negative boundary; diagnostics depend on expected bound-node combinations.

## Test/Build Signals
successful compilation in the `google` clang-tidy module; lit tests asserting expected diagnostics for each matcher binding; language-mode gating checks.

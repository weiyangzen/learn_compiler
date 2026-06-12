# Research: sources/llvm-project/clang-tools-extra/clang-tidy/google/IntegerTypesCheck.cpp

## Purpose
Provides implementation for `IntegerTypesCheck` in the Google style clang-tidy area.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `IdentifierTable`, `IntegerTypesCheck`, `isUserDefineLiteral`, `isValidAndNotInMacro`, `isBuiltinType`, `IntegerTypesCheck::IntegerTypesCheck`, `IntegerTypesCheck::storeOptions`, `IntegerTypesCheck::registerMatchers`, `IntegerTypesCheck::check`; options: `UnsignedTypePrefix`, `SignedTypePrefix`, `TypeSuffix`; matcher bindings: `tl`; diagnostics include: `consider replacing %0 with '%1'`; language gate: C++ excluding Objective-C.

## Control Flow
Clang-tidy calls `storeOptions`, `registerMatchers`, `check` during the check lifecycle; bound nodes are read from `MatchResult` in `check`.

## Dependencies
includes `"IntegerTypesCheck.h"`, `"clang/AST/ASTContext.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`, `"clang/ASTMatchers/ASTMatchers.h"`, `"clang/Basic/AttrKinds.h"`, `"clang/Basic/CharInfo.h"`, `"clang/Basic/IdentifierTable.h"`, `"clang/Basic/TargetInfo.h"`, `"clang/Lex/Lexer.h"`; namespace context `clang`, `tidy::google::runtime`; Clang AST matcher engine; source-manager/lexer APIs.

## Integration Points
Compiled with the paired header `IntegerTypesCheck.h` and registered through the owning `google` clang-tidy module. Option names here are user-visible clang-tidy configuration keys.

## Risks
macro handling is a false-positive/false-negative boundary; diagnostics depend on expected bound-node combinations.

## Test/Build Signals
successful compilation in the `google` clang-tidy module; lit tests asserting expected diagnostics for each matcher binding; option round-trip and behavior tests for `UnsignedTypePrefix`, `SignedTypePrefix`, `TypeSuffix`; language-mode gating checks.

# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/SpecialMemberFunctionsCheck.cpp

## Purpose
Provides implementation for `SpecialMemberFunctionsCheck` in the C++ Core Guidelines clang-tidy area.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `SpecialMemberFunctionsCheck`, `SpecialMemberFunctionKind`, `SpecialMemberFunctionData`, `DenseMapInfo`, `isInMacro`, `SpecialMemberFunctionsCheck::SpecialMemberFunctionsCheck`, `SpecialMemberFunctionsCheck::storeOptions`, `SpecialMemberFunctionsCheck::getCheckTraversalKind`, `SpecialMemberFunctionsCheck::registerMatchers`, `SpecialMemberFunctionsCheck::check`, `SpecialMemberFunctionsCheck::onEndOfTranslationUnit`, `SpecialMemberFunctionsCheck::checkForMissingMembers`; options: `AllowSoleDefaultDtor`, `AllowMissingMoveFunctionsWhenCopyIsDeleted`, `AllowImplicitlyDeletedCopyOrMove`, `IgnoreMacros`, `AllowMissingMoveFunctions`; matcher bindings: `dtor`, `copy-ctor`, `copy-assign`, `move-ctor`, `move-assign`, `class-def`; diagnostics include: `class '%0' defines %1 but does not define %2`; language gate: C++.

## Control Flow
Clang-tidy calls `storeOptions`, `registerMatchers`, `check`, `onEndOfTranslationUnit` during the check lifecycle; bound nodes are read from `MatchResult` in `check`.

## Dependencies
includes `"SpecialMemberFunctionsCheck.h"`, `"clang/AST/ASTContext.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`, `"llvm/ADT/StringExtras.h"`; namespace context `clang::tidy::cppcoreguidelines`; Clang AST matcher engine.

## Integration Points
Compiled with the paired header `SpecialMemberFunctionsCheck.h` and registered through the owning `cppcoreguidelines` clang-tidy module. Option names here are user-visible clang-tidy configuration keys.

## Risks
macro handling is a false-positive/false-negative boundary; diagnostics depend on expected bound-node combinations.

## Test/Build Signals
successful compilation in the `cppcoreguidelines` clang-tidy module; lit tests asserting expected diagnostics for each matcher binding; option round-trip and behavior tests for `AllowSoleDefaultDtor`, `AllowMissingMoveFunctionsWhenCopyIsDeleted`, `AllowImplicitlyDeletedCopyOrMove`, `IgnoreMacros`, `AllowMissingMoveFunctions`; language-mode gating checks.

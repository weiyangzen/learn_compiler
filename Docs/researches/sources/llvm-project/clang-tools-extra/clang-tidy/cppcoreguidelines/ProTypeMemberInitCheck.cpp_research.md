# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/ProTypeMemberInitCheck.cpp

## Purpose
Provides implementation for `ProTypeMemberInitCheck` in the C++ Core Guidelines clang-tidy area.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `InitializerPlacement`, `ProTypeMemberInitCheck`, `InitializerInsertion`, `hasDefaultConstructor`, `ProTypeMemberInitCheck::ProTypeMemberInitCheck`, `ProTypeMemberInitCheck::registerMatchers`, `ProTypeMemberInitCheck::check`, `ProTypeMemberInitCheck::storeOptions`, `ProTypeMemberInitCheck::checkMissingMemberInitializer`, `ProTypeMemberInitCheck::checkMissingBaseClassInitializer`, `ProTypeMemberInitCheck::checkUninitializedTrivialType`; options: `IgnoreArrays`, `UseAssignment`; matcher bindings: `fieldDecl`, `parent`, `ctor`, `record`, `var`; diagnostics include: `%select{|union }0constructor %select{does not|should}0 initialize`; `constructor does not initialize these bases: %0`; `uninitialized record type: %0`; language gate: C++.

## Control Flow
Clang-tidy calls `storeOptions`, `registerMatchers`, `check` during the check lifecycle; bound nodes are read from `MatchResult` in `check`; diagnostics may attach fix-it edits.

## Dependencies
includes `"ProTypeMemberInitCheck.h"`, `"../utils/LexerUtils.h"`, `"../utils/Matchers.h"`, `"../utils/TypeTraits.h"`, `"clang/AST/ASTContext.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`, `"clang/Lex/Lexer.h"`, `"llvm/ADT/SmallPtrSet.h"`; namespace context `clang::tidy::cppcoreguidelines`; Clang AST matcher engine; source-manager/lexer APIs.

## Integration Points
Compiled with the paired header `ProTypeMemberInitCheck.h` and registered through the owning `cppcoreguidelines` clang-tidy module. Option names here are user-visible clang-tidy configuration keys.

## Risks
fix-it ranges depend on exact token locations and can be unsafe in macros or unusual formatting; macro handling is a false-positive/false-negative boundary; template instantiation handling can suppress or duplicate diagnostics; source comments identify known incomplete behavior; diagnostics depend on expected bound-node combinations.

## Test/Build Signals
successful compilation in the `cppcoreguidelines` clang-tidy module; lit tests asserting expected diagnostics for each matcher binding; option round-trip and behavior tests for `IgnoreArrays`, `UseAssignment`; fix-it output checks, including macro/no-fix cases; language-mode gating checks.

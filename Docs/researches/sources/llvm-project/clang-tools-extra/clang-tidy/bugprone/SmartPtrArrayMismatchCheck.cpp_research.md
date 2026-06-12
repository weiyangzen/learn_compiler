# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/SmartPtrArrayMismatchCheck.cpp

## Purpose
Provides common logic for smart-pointer checks that diagnose scalar smart pointer template arguments initialized from `new[]`, then suggest array template arguments.

## Important APIs/Data Structures
`SmartPtrArrayMismatchCheck` is a base `ClangTidyCheck` with virtual `getSmartPointerClassMatcher()`, node ID constants, smart pointer name state, parent-declaration helpers, and fix-it insertion logic. Includes visible here: `SmartPtrArrayMismatchCheck.h`, `../utils/ASTUtils.h`, `clang/ASTMatchers/ASTMatchFinder.h`, `clang/Lex/Lexer.h`. Defined functions/methods include `SmartPtrArrayMismatchCheck::SmartPtrArrayMismatchCheck`, `SmartPtrArrayMismatchCheck::storeOptions`, `SmartPtrArrayMismatchCheck::registerMatchers`, `SmartPtrArrayMismatchCheck::check`, `FixItHint::CreateInsertion`. This file registers 1 matcher callback(s) with `Finder->addMatcher`. Diagnostic fragments include: `%0 pointer to non-array is initialized with array`.

## Control Flow
The matcher binds smart pointer construction from array `CXXNewExpr`; `check()` locates the owning declaration/template argument source range, reports the mismatch, and inserts `[]` when the range is fixable.

## Dependencies
Depends on AST matchers, `utils/ASTUtils.h`, `Lexer`, type source locations, `CXXNewExpr`, constructor declarations, and fix-it source ranges. Includes visible here: `SmartPtrArrayMismatchCheck.h`, `../utils/ASTUtils.h`, `clang/ASTMatchers/ASTMatchFinder.h`, `clang/Lex/Lexer.h`. Defined functions/methods include `SmartPtrArrayMismatchCheck::SmartPtrArrayMismatchCheck`, `SmartPtrArrayMismatchCheck::storeOptions`, `SmartPtrArrayMismatchCheck::registerMatchers`, `SmartPtrArrayMismatchCheck::check`, `FixItHint::CreateInsertion`. This file registers 1 matcher callback(s) with `Finder->addMatcher`. Diagnostic fragments include: `%0 pointer to non-array is initialized with array`.

## Integration Points
Acts as shared infrastructure for concrete checks such as `SharedPtrArrayMismatchCheck`; derived classes supply the smart pointer class matcher.

## Risks
Fix-its depend on recoverable template specialization source locations; multi-declarator statements and macros are guarded but can limit fixes; aliases may evade class matching.

## Test/Build Signals
Build/test signals include virtual matcher overrides, scalar vs array `new`, declaration parent lookup, range-fixability checks, and fix-it insertion of `[]`.

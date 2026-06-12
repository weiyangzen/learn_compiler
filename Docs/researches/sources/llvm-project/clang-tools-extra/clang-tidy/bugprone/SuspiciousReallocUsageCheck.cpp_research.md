# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/SuspiciousReallocUsageCheck.cpp

## Purpose
Detects unsafe or suspicious `realloc` patterns, especially assigning the result directly back to the original pointer and using zero-size realloc forms.

## Important APIs/Data Structures
`SuspiciousReallocUsageCheck` is a `ClangTidyCheck` with call/assignment matchers for `realloc` and helper logic comparing assigned variables and call arguments. Includes visible here: `SuspiciousReallocUsageCheck.h`, `clang/AST/ASTContext.h`, `clang/AST/StmtVisitor.h`, `clang/ASTMatchers/ASTMatchFinder.h`, `clang/ASTMatchers/ASTMatchers.h`, `clang/Lex/Lexer.h`. Defined functions/methods include `llvm::any_of`, `SuspiciousReallocUsageCheck::registerMatchers`, `SuspiciousReallocUsageCheck::check`, `CharSourceRange::getTokenRange`. Declared classes include `IsSamePtrExpr`, `FindAssignToVarBefore`. This file registers 1 matcher callback(s) with `Finder->addMatcher`. Diagnostic fragments include: `'%0' may be set to null if 'realloc' fails, which `.

## Control Flow
Matcher registration binds `realloc` calls and surrounding assignments; `check()` diagnoses when failure would lose the original allocation or when arguments imply questionable behavior.

## Dependencies
Uses AST matchers, call expressions, declaration references, source locations, and clang-tidy diagnostics. Includes visible here: `SuspiciousReallocUsageCheck.h`, `clang/AST/ASTContext.h`, `clang/AST/StmtVisitor.h`, `clang/ASTMatchers/ASTMatchFinder.h`, `clang/ASTMatchers/ASTMatchers.h`, `clang/Lex/Lexer.h`. Defined functions/methods include `llvm::any_of`, `SuspiciousReallocUsageCheck::registerMatchers`, `SuspiciousReallocUsageCheck::check`, `CharSourceRange::getTokenRange`. Declared classes include `IsSamePtrExpr`, `FindAssignToVarBefore`. This file registers 1 matcher callback(s) with `Finder->addMatcher`. Diagnostic fragments include: `'%0' may be set to null if 'realloc' fails, which `.

## Integration Points
Runs over C allocation API call sites and catches patterns before runtime memory-loss bugs occur.

## Risks
Wrapper allocation APIs are out of scope; dataflow beyond the immediate assignment is limited; intentional `realloc(ptr, 0)` behavior can be platform/API dependent.

## Test/Build Signals
Signals include direct-assignment detection, pointer-argument identity checks, zero-size cases, and diagnostics at the `realloc` call/assignment.

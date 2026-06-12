# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/ThrowKeywordMissingCheck.cpp

## Purpose
Warns when code constructs an exception-like object as a standalone expression, suggesting a missing `throw` keyword.

## Important APIs/Data Structures
`ThrowKeywordMissingCheck` is a `ClangTidyCheck` matching constructor expressions for classes whose names contain exception-like substrings. Includes visible here: `ThrowKeywordMissingCheck.h`, `clang/AST/ASTContext.h`, `clang/ASTMatchers/ASTMatchFinder.h`. Defined functions/methods include `ThrowKeywordMissingCheck::registerMatchers`, `ThrowKeywordMissingCheck::check`. Declared classes include `declared`. This file registers 1 matcher callback(s) with `Finder->addMatcher`. Diagnostic fragments include: `suspicious exception object created but `; `object type inherits from base class declared here`.

## Control Flow
Matcher registration finds temporary construction statements of exception-looking classes; `check()` diagnoses the expression as likely missing `throw`.

## Dependencies
Uses AST matchers, constructor expression nodes, class name matching, and clang-tidy diagnostics. Includes visible here: `ThrowKeywordMissingCheck.h`, `clang/AST/ASTContext.h`, `clang/ASTMatchers/ASTMatchFinder.h`. Defined functions/methods include `ThrowKeywordMissingCheck::registerMatchers`, `ThrowKeywordMissingCheck::check`. Declared classes include `declared`. This file registers 1 matcher callback(s) with `Finder->addMatcher`. Diagnostic fragments include: `suspicious exception object created but `; `object type inherits from base class declared here`.

## Integration Points
Runs as a source-level bugprone check over expression statements in C++ code.

## Risks
Exception-like names can be used for non-throwing sentinel objects; classes without conventional names are missed; macros can hide intentional construction.

## Test/Build Signals
Signals include constructor-expression matching, name-pattern coverage, and diagnostics at construction sites.

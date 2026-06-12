# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/SuspiciousSemicolonCheck.cpp

## Purpose
Warns on suspicious standalone semicolons after control statements where an empty body was likely accidental.

## Important APIs/Data Structures
`SuspiciousSemicolonCheck` is a `ClangTidyCheck` matching null statements in control-flow contexts and analyzing source layout for suspiciousness. Includes visible here: `SuspiciousSemicolonCheck.h`, `../utils/LexerUtils.h`, `clang/AST/ASTContext.h`, `clang/ASTMatchers/ASTMatchFinder.h`. Defined functions/methods include `SuspiciousSemicolonCheck::registerMatchers`, `SuspiciousSemicolonCheck::check`, `FixItHint::CreateRemoval`. This file registers 4 matcher callback(s) with `Finder->addMatcher`. Diagnostic fragments include: `potentially unintended semicolon`.

## Control Flow
Matcher registration binds `NullStmt` bodies of `if`, loop, or similar statements; `check()` evaluates token layout/indentation and emits diagnostics for likely accidental empty bodies.

## Dependencies
Uses AST matchers, source manager/lexer information, control statement nodes, and clang-tidy diagnostics. Includes visible here: `SuspiciousSemicolonCheck.h`, `../utils/LexerUtils.h`, `clang/AST/ASTContext.h`, `clang/ASTMatchers/ASTMatchFinder.h`. Defined functions/methods include `SuspiciousSemicolonCheck::registerMatchers`, `SuspiciousSemicolonCheck::check`, `FixItHint::CreateRemoval`. This file registers 4 matcher callback(s) with `Finder->addMatcher`. Diagnostic fragments include: `potentially unintended semicolon`.

## Integration Points
A syntax-oriented bugprone check that reports during AST traversal and relies on source locations rather than semantic dataflow.

## Risks
Intentional empty loops or sentinel statements can false positive; formatting heuristics can be affected by macros or unusual style.

## Test/Build Signals
Signals include matcher coverage for null statement bodies and source-location heuristics; tests should cover intentional compact forms and accidental newline-separated semicolons.

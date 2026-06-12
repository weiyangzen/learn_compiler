# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/TerminatingContinueCheck.cpp

## Purpose
Reports `continue` statements inside `do` loops nested in `switch` statements where control flow is likely mistaken or terminating in an unexpected way.

## Important APIs/Data Structures
`TerminatingContinueCheck` is a `ClangTidyCheck` using AST matchers for `continueStmt` ancestors and diagnostic emission. Includes visible here: `TerminatingContinueCheck.h`, `clang/ASTMatchers/ASTMatchFinder.h`, `clang/Lex/Lexer.h`, `clang/Tooling/FixIt.h`. Defined functions/methods include `TerminatingContinueCheck::registerMatchers`, `TerminatingContinueCheck::check`, `tooling::fixit::createReplacement`. This file registers 1 matcher callback(s) with `Finder->addMatcher`. Diagnostic fragments include: `'continue' in loop with false condition is equivalent to 'break'`.

## Control Flow
Matcher registration binds problematic `continue` statements in specific loop/switch contexts; `check()` emits a diagnostic at the `continue` location.

## Dependencies
Uses AST matchers, loop/switch statement nodes, and clang-tidy diagnostics. Includes visible here: `TerminatingContinueCheck.h`, `clang/ASTMatchers/ASTMatchFinder.h`, `clang/Lex/Lexer.h`, `clang/Tooling/FixIt.h`. Defined functions/methods include `TerminatingContinueCheck::registerMatchers`, `TerminatingContinueCheck::check`, `tooling::fixit::createReplacement`. This file registers 1 matcher callback(s) with `Finder->addMatcher`. Diagnostic fragments include: `'continue' in loop with false condition is equivalent to 'break'`.

## Integration Points
Runs as a focused control-flow bugprone check during AST traversal.

## Risks
Some low-level control-flow constructs intentionally rely on this behavior; matcher specificity must avoid ordinary loop continues.

## Test/Build Signals
Signals include matched ancestor combinations and diagnostics for the continue token; tests should distinguish `while`, `for`, and `do` contexts.

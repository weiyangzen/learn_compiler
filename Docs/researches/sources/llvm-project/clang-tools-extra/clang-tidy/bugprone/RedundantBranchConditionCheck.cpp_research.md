# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/RedundantBranchConditionCheck.cpp

## Purpose
Finds nested branch conditions that repeat a condition variable already known to be true in an enclosing `if`, then offers removals that preserve side effects where possible.

## Important APIs/Data Structures
`RedundantBranchConditionCheck` is a `ClangTidyCheck`; helpers use `ExprMutationAnalyzer`, alias detection, bound node IDs for outer/inner `if` statements, and lexer helpers for source-range fix-its. Includes visible here: `RedundantBranchConditionCheck.h`, `../utils/Aliasing.h`, `../utils/LexerUtils.h`, `clang/AST/ASTContext.h`, `clang/ASTMatchers/ASTMatchFinder.h`, `clang/Analysis/Analyses/ExprMutationAnalyzer.h`, `clang/Lex/Lexer.h`. Defined functions/methods include `RedundantBranchConditionCheck::registerMatchers`, `RedundantBranchConditionCheck::check`, `FixItHint::CreateRemoval`, `CharSourceRange::getTokenRange`, `FixItHint::CreateInsertion`, `utils::lexer::findNextTokenSkippingComments`. This file registers 1 matcher callback(s) with `Finder->addMatcher`. Diagnostic fragments include: `redundant condition %0`.

## Control Flow
`registerMatchers()` finds integer local/parameter variables in an outer condition and a matching inner `if`; `check()` rejects mutated or aliased variables, diagnoses the inner condition, and removes either the whole inner `if` wrapper or the redundant operand.

## Dependencies
Depends on `utils/Aliasing.h`, `utils/LexerUtils.h`, Clang AST matchers, `ExprMutationAnalyzer`, `Lexer`, and fix-it source ranges. Includes visible here: `RedundantBranchConditionCheck.h`, `../utils/Aliasing.h`, `../utils/LexerUtils.h`, `clang/AST/ASTContext.h`, `clang/ASTMatchers/ASTMatchFinder.h`, `clang/Analysis/Analyses/ExprMutationAnalyzer.h`, `clang/Lex/Lexer.h`. Defined functions/methods include `RedundantBranchConditionCheck::registerMatchers`, `RedundantBranchConditionCheck::check`, `FixItHint::CreateRemoval`, `CharSourceRange::getTokenRange`, `FixItHint::CreateInsertion`, `utils::lexer::findNextTokenSkippingComments`. This file registers 1 matcher callback(s) with `Finder->addMatcher`. Diagnostic fragments include: `redundant condition %0`.

## Integration Points
The check plugs into clang-tidy through match callbacks and produces fix-its that rewrite nested branches in user code.

## Risks
The matcher only handles limited binary condition shapes; alias analysis is conservative and can suppress real findings; fix-it correctness depends on exact source locations and side-effect handling.

## Test/Build Signals
Inline FIXME comments identify unsupported longer clauses and future alias tracking; build coverage needs AST matcher/fix-it tests for `&&`, `||`, compound bodies, comments, and mutation boundaries.

# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/ElseAfterReturnCheck.cpp

## Purpose
Implements the `readability-else-after-return` clang-tidy check. It diagnoses `else` branches after an interrupting `then` branch, where the `else` can usually be removed to reduce nesting. It also produces fix-its when source scopes and declaration lifetimes make the rewrite safe.

## Important APIs/Data Structures
The file defines `PPConditionalCollector`, which records preprocessor conditional ranges in `ElseAfterReturnCheck::ConditionalBranchMap`. Local AST matchers `stripLabelLikeStatements` and `hasFinalStmt` normalize labels and compound statements before matching a final `return`, `continue`, `break`, `throw`, or call to a `noreturn` function. Helpers inspect condition/init variable uses in the `else` branch and build removals with `tooling::fixit`.

## Control Flow
`registerPPCallbacks` installs the preprocessor collector. `registerMatchers` matches `if` statements with an interrupting final statement in the `then` branch and an `else`, scoped under a compound statement. `check` rejects cases split by preprocessor branch endings, decides whether the `if` is last in its scope, handles unfixable declarations or condition variables, and otherwise removes `else` plus braces. Special paths can hoist `if` init declarations or condition-variable declarations when the statement is last in scope.

## Dependencies
Uses Clang AST matchers, `ASTContext`, `Lexer`, `Preprocessor`, `PPCallbacks`, and `clang::tooling::fixit`. LLVM support comes from `SmallVector`, `DenseMap` through the header, and range algorithms.

## Integration Points
The implementation backs the check class declared in `ElseAfterReturnCheck.h` and is registered by the readability clang-tidy module outside this file. It relies on the clang-tidy option store for `WarnOnUnfixable` and `WarnOnConditionVariables`.

## Risks
Fix-it correctness depends on source locations, macro expansion remapping, and declaration lifetime analysis. The preprocessor conditional guard prevents unsafe rewrites across `#if` blocks, but unusual macros or mixed expansion/file locations may still force warning-only behavior. Moving condition variables is intentionally limited to last-in-scope cases.

## Test/Build Signals
Relevant tests should cover return/break/continue/throw/noreturn cases, labels, declarations inside `else`, condition variables, if-init statements, macro expansions, and preprocessor-conditional boundaries. Build signals are clang-tidy readability tests and fix-it verification.

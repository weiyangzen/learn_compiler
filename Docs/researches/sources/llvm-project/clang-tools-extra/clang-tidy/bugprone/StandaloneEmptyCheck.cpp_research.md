# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/StandaloneEmptyCheck.cpp

## Purpose
Warns when the result of `empty()` is ignored, and suggests `clear()` when an appropriate non-const zero-argument clear method exists.

## Important APIs/Data Structures
`StandaloneEmptyCheck` uses AST matchers for member and non-member `empty` calls, `HeuristicResolver` to find `clear`, and helper logic for parent conditions/statement expressions. Includes visible here: `StandaloneEmptyCheck.h`, `clang/AST/ASTContext.h`, `clang/AST/Decl.h`, `clang/AST/DeclBase.h`, `clang/AST/DeclCXX.h`, `clang/AST/Expr.h`, `clang/AST/ExprCXX.h`, `clang/AST/Stmt.h`. Defined functions/methods include `StandaloneEmptyCheck::registerMatchers`, `StandaloneEmptyCheck::check`, `FixItHint::CreateReplacement`, `std::string`, `CharSourceRange::getTokenRange`. This file registers 2 matcher callback(s) with `Finder->addMatcher`. Diagnostic fragments include: `ignoring the result of 'empty()'; did you mean 'clear()'? `; `ignoring the result of 'empty()'`; `ignoring the result of '%0'; did you mean 'clear()'?`; `ignoring the result of '%0'`.

## Control Flow
`registerMatchers()` binds standalone `empty()` calls; `check()` skips expression parents, conditions, returns, and GNU statement-expression results, then diagnoses or creates a `clear()` fix-it.

## Dependencies
Depends on many Clang AST node classes, AST matchers, `Lexer`, `HeuristicResolver`, source locations, and fix-it hints. Includes visible here: `StandaloneEmptyCheck.h`, `clang/AST/ASTContext.h`, `clang/AST/Decl.h`, `clang/AST/DeclBase.h`, `clang/AST/DeclCXX.h`, `clang/AST/Expr.h`, `clang/AST/ExprCXX.h`, `clang/AST/Stmt.h`. Defined functions/methods include `StandaloneEmptyCheck::registerMatchers`, `StandaloneEmptyCheck::check`, `FixItHint::CreateReplacement`, `std::string`, `CharSourceRange::getTokenRange`. This file registers 2 matcher callback(s) with `Finder->addMatcher`. Diagnostic fragments include: `ignoring the result of 'empty()'; did you mean 'clear()'? `; `ignoring the result of 'empty()'`; `ignoring the result of '%0'; did you mean 'clear()'?`; `ignoring the result of '%0'`.

## Integration Points
Runs inside clang-tidy as a source-rewriting check and supports both member calls (`obj.empty()`) and ADL/non-member calls (`empty(obj)`).

## Risks
`empty()` may be intentionally called for side effects in unusual APIs; `clear()` lookup is heuristic and qualifier-sensitive; source text replacement can be blocked by macros or unusual formatting.

## Test/Build Signals
Signals include separate member/non-member matchers, skipped control-flow contexts, `clear()` candidate lookup, and fix-it replacement text generation.

# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/SizeofExpressionCheck.cpp

## Purpose
Catches a broad set of suspicious `sizeof` and `alignof` expression patterns such as `sizeof(sizeof(...))`, pointer-size confusion, comparisons to constants, and broken array-size formulas.

## Important APIs/Data Structures
`SizeofExpressionCheck` stores eight warning options and defines custom matchers for integer literal thresholds, nested `sizeof`, `offsetof`, and type-size evaluation. Includes visible here: `SizeofExpressionCheck.h`, `../utils/Matchers.h`, `clang/AST/ASTContext.h`, `clang/ASTMatchers/ASTMatchFinder.h`. Defined functions/methods include `CharUnits::Zero`, `SizeofExpressionCheck::SizeofExpressionCheck`, `SizeofExpressionCheck::storeOptions`, `SizeofExpressionCheck::registerMatchers`, `SizeofExpressionCheck::check`, `ASTContext::hasSameType`. Option keys/constants referenced here include `, true)),
      WarnOnSizeOfIntegerExpression(
          Options.get(`, `, true)),
      WarnOnSizeOfCompareToConstant(
          Options.get(`, `, true)),
      WarnOnSizeOfPointer(Options.get(`, `, true)),
      WarnOnSizeOfInLoopTermination(
          Options.get(`. This file registers 15 matcher callback(s) with `Finder->addMatcher`. Custom AST matchers declared here include `IntegerLiteral, isBiggerThan, unsigned, N`, `Expr, hasSizeOfDescendant, int, Depth,
               ast_matchers::internal::Matcher<Expr>, InnerMatcher`, `Expr, offsetOfExpr`. Diagnostic fragments include: `suspicious usage of 'sizeof(K)'; did you mean 'K'?`; `suspicious usage of 'sizeof()' on an expression `; `suspicious usage of 'sizeof(this)'; did you mean 'sizeof(*this)'`; `suspicious usage of 'sizeof(char*)'; do you mean 'strlen'?`.

## Control Flow
`registerMatchers()` conditionally installs many matchers based on options; `check()` dispatches by bound node names and emits specialized diagnostics for constants, `this`, string literals, pointer arithmetic, division/multiplication formulas, and loop termination.

## Dependencies
Uses clang-tidy matcher utilities, AST context type-size APIs, `CharUnits`, array/pointer/member-pointer type inspection, and option serialization. Includes visible here: `SizeofExpressionCheck.h`, `../utils/Matchers.h`, `clang/AST/ASTContext.h`, `clang/ASTMatchers/ASTMatchFinder.h`. Defined functions/methods include `CharUnits::Zero`, `SizeofExpressionCheck::SizeofExpressionCheck`, `SizeofExpressionCheck::storeOptions`, `SizeofExpressionCheck::registerMatchers`, `SizeofExpressionCheck::check`, `ASTContext::hasSameType`. Option keys/constants referenced here include `, true)),
      WarnOnSizeOfIntegerExpression(
          Options.get(`, `, true)),
      WarnOnSizeOfCompareToConstant(
          Options.get(`, `, true)),
      WarnOnSizeOfPointer(Options.get(`, `, true)),
      WarnOnSizeOfInLoopTermination(
          Options.get(`. This file registers 15 matcher callback(s) with `Finder->addMatcher`. Custom AST matchers declared here include `IntegerLiteral, isBiggerThan, unsigned, N`, `Expr, hasSizeOfDescendant, int, Depth,
               ast_matchers::internal::Matcher<Expr>, InnerMatcher`, `Expr, offsetOfExpr`. Diagnostic fragments include: `suspicious usage of 'sizeof(K)'; did you mean 'K'?`; `suspicious usage of 'sizeof()' on an expression `; `suspicious usage of 'sizeof(this)'; did you mean 'sizeof(*this)'`; `suspicious usage of 'sizeof(char*)'; do you mean 'strlen'?`.

## Integration Points
A high-surface clang-tidy check whose options allow teams to tune noisy categories independently; it shares utility matchers from `../utils/Matchers.h`.

## Risks
The matcher set is complex and has source FIXME notes for untested branches; dependent/incomplete types and macro-heavy formulas can be hard to classify without false positives.

## Test/Build Signals
Signals include option defaults, conditional matcher installation, bound-node dispatch paths, and diagnostics for each suspicious pattern family.

# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/ChainedComparisonCheck.cpp

Purpose
- Implements `bugprone-chained-comparison`, warning on expressions like `a < b < c` that parse as chained binary/operator-call comparisons.

Important APIs/data structures
- Defines comparison recognizers for `BinaryOperator` and `CXXOperatorCallExpr`, custom child-comparison matchers, and `ChainedComparisonData` that flattens operators/operands into a diagnostic name.

Control flow
- Constructor reads `IgnoreMacros`; matcher finds outermost comparison with comparison child; `check()` optionally skips macro-origin expressions, diagnoses the chain, and emits notes for each operand placeholder.

Dependencies
- Depends on ASTContext, ASTMatchers, LLVM `SmallString`/`SmallVector`.

Integration points
- Registered as `bugprone-chained-comparison`; header stores option and uses spelled-source traversal.

Risks
- Overloaded operator support assumes binary comparison operator calls; macro suppression only checks begin location; flattening ignores parenthesized order once the pattern matches.

Test/build signals
- Tests should cover built-in comparisons, overloaded comparisons, parenthesized intended order, macro option, operand notes, and option storage.

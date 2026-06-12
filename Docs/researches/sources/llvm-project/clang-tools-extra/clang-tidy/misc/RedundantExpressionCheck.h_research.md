# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/RedundantExpressionCheck.h

## Purpose
Declares the clang-tidy check for redundant or ineffective expressions.

## Important APIs/Data Structures
`RedundantExpressionCheck` derives from `ClangTidyCheck`, has an inline constructor, overrides matcher registration and `check`, and declares private helper dispatchers `checkArithmeticExpr`, `checkBitwiseExpr`, and `checkRelationalExpr`.

## Control Flow
The implementation binds many matcher IDs and calls the three helper dispatchers from the main `check` method.

## Dependencies
Includes clang-tidy base APIs; implementation supplies matcher, lexer, and integer-analysis dependencies.

## Integration Points
Registered by the misc module as `misc-redundant-expression`.

## Risks
The header is stateless; all behavioral complexity is hidden in the implementation, so helper signatures must stay synchronized with matcher binding names.

## Test/Build Signals
Build should validate helper declarations match definitions. Tests should cover each helper path.

# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/InconsistentIfElseBracesCheck.cpp

## Purpose
Implements `readability-inconsistent-ifelse-braces`, which requires all branches in an `if`/`else` chain to use braces once any branch in the chain uses braces.

## Important APIs/Data Structures
`ignoreAttributed` unwraps `AttributedStmt` nodes. `shouldHaveBraces` recursively checks whether any branch in an `if`/`else if` chain already uses `CompoundStmt`. The implementation delegates brace insertion details to `utils::getBraceInsertionsHints`.

## Control Flow
`registerMatchers` binds top-level `if` statements with an `else`, excluding `if consteval` and nested `if` parents. `check` determines whether the chain should use braces and calls `checkIfStmt`. That recursive helper emits diagnostics for unbraced then/else bodies and descends into nested `if` statements. `emitDiagnostic` handles macro locations warning-only and otherwise attaches opening and closing brace fix-its.

## Dependencies
Uses AST matchers, `ASTContext`, `Stmt`, `SourceLocation`, `Lexer`, and local `utils/BracesAroundStatement.h`.

## Integration Points
Backs `InconsistentIfElseBracesCheck.h` and shares brace insertion behavior with other clang-tidy checks through the utility helper.

## Risks
Nested `else if` recursion and attributed statements are easy places for missed branches. Macro locations cannot safely receive fix-its. The matcher intentionally starts only at outer `if` statements, so parent detection is part of correctness.

## Test/Build Signals
Tests should cover nested `else if` chains, attributed branches, macro branches, `if consteval`, already-braced branches, and exact brace fix-it placement.

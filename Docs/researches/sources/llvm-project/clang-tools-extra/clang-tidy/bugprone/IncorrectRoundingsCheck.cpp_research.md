# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/IncorrectRoundingsCheck.cpp

## Purpose
Implements detection of the idiom that casts `floating + 0.5` to an integer as a rounding operation. The check warns because this form mishandles negative values and does not match proper rounding semantics.

## Important APIs/Data Structures
Defines a local `floatHalf` matcher for floating literals equal to 0.5. The main matcher binds the surrounding cast as `CastExpr`.

## Control Flow
`registerMatchers` finds explicit casts to integer types whose subexpression is a parenthesized/cast-stripped binary `+` with a floating expression and a half literal. `check` emits a warning and suggests `lround` with `<cmath>`.

## Dependencies
Depends on `ASTMatchFinder`, `ASTMatchers`, and `<cmath>`/LLVM floating value support for comparing the literal. It operates entirely on expression AST nodes.

## Integration Points
Integrated as a small AST check and diagnostic. It does not insert an include or rewrite the call, so remediation remains manual despite the suggested function.

## Risks
The matcher intentionally targets a narrow idiom and may miss equivalent expressions such as `0.5 + x`, constants through variables, or alternative casts. It may flag code where truncation-after-bias is deliberately desired.

## Test/Build Signals
Tests should cover C-style casts, functional/static casts if matched, integer versus floating targets, `+ 0.5` with parentheses/casts, negative examples with other constants, and diagnostic text. Build signals are matcher and APFloat comparison compatibility.

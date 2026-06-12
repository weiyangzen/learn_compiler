# Research: sources/llvm-project/clang-tools-extra/clang-tidy/abseil/DurationDivisionCheck.cpp

## Purpose
`DurationDivisionCheck.cpp` detects `operator/` between two `absl::Duration` values when the result is implicitly converted to a non-integer type, suggesting `absl::FDivDuration()`.

## Important APIs/Data Structures
Important APIs are `DurationDivisionCheck::registerMatchers()`, `check()`, AST matcher nodes for `CXXOperatorCallExpr`, `implicitCastExpr`, `hasImplicitDestinationType()`, and lexer end-of-token computation for insertion fix-its.

## Control Flow
The matcher, using `traverse(TK_AsIs)`, finds an implicit cast from a duration `/` operator call to a non-integer destination, excluding explicit static/C-style cast parents and template instantiations. `check()` emits a diagnostic at the operator location and builds three fix-its: insert `absl::FDivDuration(` before the call, replace `/` with `, `, and insert `)` after the expression.

## Dependencies
It depends on Clang AST context, AST matchers, `Lexer::getLocForEndOfToken()`, source manager spelling locations, and the `absl::Duration` type name.

## Integration Points
The check is registered as `abseil-duration-division` and is independent of `DurationRewriter.cpp` compared with the other duration checks.

## Risks
The matcher targets implicit non-integer conversions because plain duration division performs integer division. Complex macro or overloaded expression formatting may affect fix placement. Explicit casts and template instantiations are intentionally excluded.

## Test/Build Signals
Test signals include diagnostics for assigning duration division to `double`, fix-it conversion to `absl::FDivDuration(a, b)`, no warning for integer results, no warning under explicit casts, and no template-instantiation noise.


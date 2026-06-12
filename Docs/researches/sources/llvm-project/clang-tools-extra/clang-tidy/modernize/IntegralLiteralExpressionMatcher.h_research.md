# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/IntegralLiteralExpressionMatcher.h

## Purpose
Declares the token-level integral literal expression matcher used by macro modernization.

## Important APIs/data structures
Defines `LiteralSize` values from `Unknown` through `UnsignedLongLong`. `IntegralLiteralExpressionMatcher` stores iterators over token arrays, comma policy, and the largest literal size observed. It declares parser methods for each expression precedence level.

## Control flow
Clients construct the matcher with token input and call `match`; after a successful or failed parse, `largestLiteralSize` reports the largest literal suffix class encountered during traversal.

## Dependencies
Depends on clang `Token`, `tok::TokenKind`, and LLVM `ArrayRef`.

## Integration points
Used by `MacroToEnumCheck` to validate macro bodies before grouping them into enum replacement candidates.

## Risks
Iterator state is single-pass and mutable; one object should not be reused for multiple independent parses.

## Test/build signals
Header build validates token kind template declarations. Unit-style tests can instantiate with synthetic tokens where available.

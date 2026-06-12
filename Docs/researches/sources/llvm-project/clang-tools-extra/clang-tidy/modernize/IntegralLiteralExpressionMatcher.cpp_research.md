# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/IntegralLiteralExpressionMatcher.cpp

## Purpose
Implements a lightweight token parser that recognizes whole expressions composed of integral literals and operators. It supports `MacroToEnumCheck` by deciding whether macro replacement lists are enum-compatible constant initializers.

## Important APIs/data structures
Uses `IntegralLiteralExpressionMatcher` state over an `ArrayRef<Token>` with `Current`, `End`, `LargestSize`, and `CommaAllowed`. Helpers classify integral versus floating/complex literal tokens and derive `LiteralSize` from integer suffixes.

## Control flow
Parsing is recursive descent by C++ precedence: unary, multiplicative, additive, shift, three-way compare, relational, equality, bitwise, logical, conditional, comma, and expression. `match` accepts a top-level conditional expression only and requires all tokens consumed. Parenthesized subexpressions may use full `expr`, allowing commas when configured.

## Dependencies
Depends on clang lexical tokens and token kinds, LLVM `ArrayRef`, and C library character classification.

## Integration points
`MacroToEnumCheck` constructs this matcher with C/C++-specific comma allowance and uses `largestLiteralSize` to reject large C literal types.

## Risks
This is not a full C++ constant-expression parser. It intentionally accepts only literal/operator forms and can reject valid constant expressions involving identifiers or casts. Token spelling must be available through `Token::getLiteralData`.

## Test/build signals
Tests should cover integer suffix sizing, hexadecimal floating rejection, decimal floating rejection, unary and binary precedence, conditional expressions including GNU omitted middle operand, comma allowance, and full-token consumption.

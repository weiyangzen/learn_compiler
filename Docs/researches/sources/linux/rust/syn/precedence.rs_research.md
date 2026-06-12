# Research: sources/linux/rust/syn/precedence.rs

## Purpose
This file centralizes expression precedence ordering used by parsing and, especially, printing to decide when subexpressions need parentheses.

## Important APIs/data structures
- `Precedence` enum orders `Jump`, `Assign`, `Range`, logical, comparison, bitwise, shift, arithmetic, cast, prefix, and unambiguous expression forms.
- `Precedence::MIN` is the lowest precedence.
- `Precedence::of_binop` maps `BinOp` variants to precedence.
- `Precedence::of` maps `Expr` variants to precedence when printing is enabled.

## Control flow
Binary operators are categorized directly. Expression precedence is selected by matching each `Expr` variant; jump expressions with payloads are low precedence, plain `break`/`return`/`yield` are unambiguous, closures with explicit returns may account for outer attributes, and many full-expression variants use `prefix_attrs` to downgrade precedence when outer attributes are present.

## Dependencies
It depends on `op::BinOp`, optional `expr::Expr` and concrete expression structs, optional attributes, and return type information.

## Integration points
Expression printing uses this module to preserve Rust semantics while minimizing parentheses. Other modules that print statements or patterns indirectly rely on expression printing correctness.

## Risks
Incorrect precedence causes generated token streams to parse differently. Attribute-sensitive precedence is subtle because an otherwise unambiguous expression can need prefix handling when outer attributes are printed.

## Test/build signals
The enum follows the Rust Reference precedence order. Most code is printing-gated, with additional `full` branches for full expression variants.

# Research: sources/linux/rust/syn/scan_expr.rs

## Purpose
This file implements a compact scanner that consumes tokens shaped like an expression without building a full expression AST. It is used where Syn needs to recognize expression boundaries.

## Important APIs/data structures
- `Input` enumerates state-machine predicates such as keyword, punctuation, consume ident/literal/lifetime, expect path/type/turbofish, can-begin-expression, empty, and otherwise.
- `Action` changes state, increments or decrements nested control-flow depth, or finishes.
- Static transition tables include `INIT`, `POSTFIX`, `ASYNC`, `BLOCK`, `PATTERN`, `RANGE`, and other grammar states.
- `scan_expr(input: ParseStream) -> Result<()>` is the exported scanner.

## Control flow
`scan_expr` loops through the current state's transition table. A matching input predicate consumes tokens or delegates to real parsers such as `ExprPath`, `Type::without_plus`, `AngleBracketedGenericArguments`, `BinOp`, and `Lit`. Actions update the state table or depth. `Finish` succeeds only at depth zero; otherwise unsupported paths produce `input.error("unsupported expression")`.

## Dependencies
It depends on `proc_macro2` token details, `ParseStream`, `BinOp`, `Expr`, `ExprPath`, `Lifetime`, `Lit`, `Token`, `Type`, and path generic arguments.

## Integration points
The scanner sits between raw token cursor handling and expression parsing. It can validate or skip expression-shaped input in contexts where constructing full `Expr` would be too broad or expensive.

## Risks
Table-driven grammar is hard to audit and may lag Rust syntax. Incorrect depth transitions around `if`/`else`, `match`, loops, closures, ranges, and nested braces can overconsume or underconsume tokens.

## Test/build signals
Build success depends on parser APIs remaining compatible. Meaningful tests should cover closures, ranges, async/const blocks, control-flow expressions, field/method postfixes, and unsupported-expression errors.

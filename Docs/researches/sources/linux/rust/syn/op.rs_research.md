# Research: sources/linux/rust/syn/op.rs

## Purpose

This file defines syntax tree enums for Rust unary and binary operators, plus parsing and printing implementations. It provides the operator nodes used by expression ASTs and any parser that needs to consume an operator token as data.

## Important APIs/Data Structures

- `BinOp` is a non-exhaustive enum covering arithmetic, logical, bitwise, shift, comparison, and compound-assignment operators: `+`, `-`, `*`, `/`, `%`, `&&`, `||`, `^`, `&`, `|`, `<<`, `>>`, `==`, `<`, `<=`, `!=`, `>=`, `>`, `+=`, `-=`, `*=`, `/=`, `%=`, `^=`, `&=`, `|=`, `<<=`, and `>>=`.
- `UnOp` is a non-exhaustive enum for dereference `*`, logical not `!`, and numeric negation `-`.
- Each variant stores the corresponding `Token![...]`, preserving span information.
- `Parse for BinOp` and `Parse for UnOp` consume operator tokens into enum variants.
- `ToTokens` for both enums delegates to the contained token.

## Control Flow

- `BinOp::parse` checks multi-character and assignment operators before shorter prefixes so `+=`, `&&`, `<<=`, and similar forms are not split or misclassified.
- If no binary operator matches, it returns `input.error("expected binary operator")`.
- `UnOp::parse` uses `lookahead1` to check `*`, `!`, and `-`, returning the aggregated lookahead error on failure.
- Printing is a direct match over variants that emits the stored token unchanged.

## Dependencies

- Uses `ast_enum!` from `macros.rs` for enum declarations.
- Parsing depends on `crate::parse::{Parse, ParseStream}` and `crate::error::Result`.
- Printing depends on `quote::ToTokens` and `proc_macro2::TokenStream`.
- The token variants depend on the `Token![...]` macro from `token`.

## Integration Points

- Re-exported from `lib.rs` as `BinOp` and `UnOp` when `full` or `derive` is enabled.
- Expression parsing and printing use these nodes in binary and unary expression variants.
- Because variants carry token structs, diagnostics and re-emitted code preserve operator spans.

## Risks

- Operator parse order is critical. Adding a new operator-like token requires checking longer forms before shorter prefixes.
- The enums are non-exhaustive, so downstream exhaustive matches must include a fallback.
- `BinOp::parse` uses a fixed custom error rather than `lookahead1`, so it does not list all expected operators the way `UnOp` does.

## Test/Build Signals

- Tests should cover every operator variant, especially prefix conflicts such as `>`, `>>`, `>>=`, `<`, `<<`, and `<<=`.
- Printing tests should verify round-trip token preservation and spans where relevant.
- Build signals are feature combinations with `parsing` and `printing` under `full` or `derive`.

# Research: sources/linux/rust/syn/expr.rs

## Purpose

This file defines Syn's Rust expression AST, expression-adjacent helper types, and the parsing and printing logic for expressions. It covers both the full Rust expression grammar under `full` and a smaller derive-oriented subset used without `full`.

## Important APIs and Data Structures

- `Expr` is a non-exhaustive syntax tree enum containing expression variants such as arrays, calls, casts, paths, literals, macros, structs, ranges, loops, matches, closures, and verbatim tokens.
- Expression structs store attributes, syntax tokens, and child AST nodes for each variant.
- `Expr::PLACEHOLDER` is an invalid placeholder expression used for AST manipulation.
- `Expr::parse_without_eager_brace` parses ambiguous condition-like positions where trailing braces should not become struct literals.
- `Expr::parse_with_earlier_boundary_rule` parses statement-head and match-arm positions with earlier expression boundaries.
- `Expr::peek` classifies whether the next token can begin an expression.
- `Member` and `Index` represent named and tuple field access.
- `FieldValue`, `Label`, `Arm`, `RangeLimits`, and `PointerMutability` model struct literal fields, loop labels, match arms, ranges, and raw pointer mutability.

## Control Flow

Expression parsing is centered on a precedence-climbing parser. `Parse for Expr` calls `ambiguous_expr`, which parses a unary/trailer/atom left-hand side and then enters `parse_expr`. `parse_expr` loops over binary operators, assignment, ranges, and casts according to `Precedence`; `parse_binop_rhs` recursively handles tighter or right-associative operators. Chained comparisons are rejected.

Atomic parsing dispatches by leading token. Under `full`, it handles groups, literals, async and try blocks, closures, built-in verbatim syntax, paths/macros/struct literals, tuples, break/continue/return, arrays/repeats, let guards, control-flow expressions, ranges, inference, and labels. Without `full`, unsupported expression forms either become verbatim block expressions in a narrow case or produce a feature error.

Trailer parsing repeatedly extends atoms into calls, method calls, field access, tuple indexes, indexing, await, and try expressions. Special handling converts tokens like `.0.1` represented as a float literal into multiple tuple-field accesses. Struct literal parsing handles field shorthand and `..rest`.

Printing dispatches through `print_expr` and variant-specific `ToTokens` implementations. It uses `FixupContext` from `fixup.rs` to decide when subexpressions need parentheses for precedence, statement-boundary, match-arm, and condition correctness. Many full-expression printers also separate outer and inner attributes.

## Dependencies

The file depends on almost every major AST area: attributes, errors, identifiers, lifetimes, literals, macros, operators, parsing buffers, patterns, paths, precedence, punctuated lists, statements/blocks, tokens, types, verbatim recovery, and `proc_macro2`. Printing depends on `quote`, path printing, classification helpers, and `FixupContext`. Parsing uses speculative advancement for ambiguous grammar paths.

## Integration Points

`Expr` is consumed across Syn by item, statement, pattern guard, field, derive, and macro parsers. `data.rs` uses `Expr` for enum discriminants. `fixup.rs` depends on the expression variants to preserve round-trip parse behavior during printing. `Member` and `Index` integrate with both expression field access and struct/variant field iteration in `data.rs`.

## Risks

Rust expression grammar has many ambiguity rules that are not pure precedence, especially around trailing braces, ranges, statement boundaries, match arms, closures, casts, and jump expressions. Small parser changes can alter accepted syntax or diagnostics. Feature-gated differences are significant: non-`full` mode has a much smaller AST surface and relies on verbatim fallback for some inputs. The `Expr` enum is non-exhaustive, so downstream code must retain fallback handling.

## Test and Build Signals

Important signals include parse/quote round trips for every expression variant, precedence and associativity tests, tests for rejected chained comparisons and invalid cast trailers, condition parsing with and without eager struct literals, match-arm comma behavior, closure parsing, tuple-index splitting, and feature matrix builds for `full`, `derive`, `parsing`, and `printing`. Diagnostic snapshots are valuable for ambiguous grammar cases.

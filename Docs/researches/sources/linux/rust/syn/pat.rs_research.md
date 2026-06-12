# Research: sources/linux/rust/syn/pat.rs

## Purpose
This file defines pattern AST nodes and their parsing/printing behavior for function parameters, locals, match arms, destructuring, and related Rust grammar positions.

## Important APIs/data structures
- `Pat` is a non-exhaustive enum covering const, ident, literal, macro, or-pattern, paren, path, range, reference, rest, slice, struct, tuple, tuple-struct, type, verbatim, and wildcard patterns.
- Structs include `PatIdent`, `PatOr`, `PatParen`, `PatReference`, `PatRest`, `PatSlice`, `PatStruct`, `PatTuple`, `PatTupleStruct`, `PatType`, `PatWild`, and `FieldPat`.
- Public parsers on `Pat` are `parse_single`, `parse_multi`, and `parse_multi_with_leading_vert`.

## Control flow
`parse_single` dispatches by lookahead into path/macro/struct/range, wildcard, box-verbatim, literals/ranges, bindings, references, parentheses/tuples, slices, rest, and const blocks. `multi_pat_impl` wraps one or more single patterns into `PatOr`. Struct and tuple patterns parse nested `Punctuated` pattern lists; range parsing converts acceptable bounds into expression-backed `PatRange`.

## Dependencies
It depends on attributes, expressions, identifiers, paths/QSelf, `Punctuated`, statement blocks for const patterns, tokens, types, macros, and verbatim recovery.

## Integration points
Statement parsing uses `Pat::parse_single` for `let` bindings. `parse_quote!` uses `parse_multi_with_leading_vert` for pattern special cases. Path parsing supplies qpaths used by path, struct, tuple-struct, and macro patterns.

## Risks
Pattern grammar is context-sensitive, especially top-level `|`, range bounds, `box` patterns, const blocks, and slice rest/range ambiguity. Several unsupported or edition-sensitive forms are preserved as `Verbatim`.

## Test/build signals
Parsing and printing are feature-gated. Documentation comments describe edition behavior for `pat` and `pat_param`. Printing must preserve commas for one-element tuple patterns and struct-rest formatting.

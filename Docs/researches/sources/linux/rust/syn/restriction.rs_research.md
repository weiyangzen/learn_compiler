# Research: sources/linux/rust/syn/restriction.rs

## Purpose
This file defines visibility and reserved field-mutability restriction AST nodes, including parsing and printing for Rust `pub` visibility forms.

## Important APIs/data structures
- `Visibility` is `Public(Token![pub])`, `Restricted(VisRestricted)`, or `Inherited`.
- `VisRestricted` stores `pub`, parentheses, optional `in`, and a boxed `Path`.
- `FieldMutability` currently only has `None`, reserving room for RFC 3323-style restrictions.

## Control flow
`Parse for Visibility` first recognizes an empty none-delimited group from an unmatched `$:vis` macro matcher as inherited visibility. If `pub` is present, `parse_pub` checks for parenthesized restrictions. It speculatively parses `pub(crate)`, `pub(self)`, `pub(super)`, or `pub(in path)` and advances the real stream only when the restriction parse is validated; otherwise it returns plain public visibility.

## Dependencies
It depends on `Path`, delimiter tokens, identifiers, `ParseStream`, and speculative parsing support.

## Integration points
Item, field, and parse_quote field parsing rely on `Visibility`. `Path::parse_mod_style` supplies the path grammar for restricted visibility.

## Risks
`pub (...)` is ambiguous with tuple field syntax. The parser explicitly checks restricted content emptiness for `crate/self/super` to avoid misinterpreting tuple fields.

## Test/build signals
Parsing and printing are feature-gated. Comments reference a historical ambiguity issue, which is a useful regression target for visibility parsing.

# Research: sources/linux/rust/syn/path.rs

## Purpose
This file defines Rust path syntax, generic path arguments, associated type/const constraints, parenthesized function-style arguments, and qualified self paths.

## Important APIs/data structures
- `Path` stores optional leading `::` plus `Punctuated<PathSegment, Token![::]>`.
- `PathSegment` combines an `Ident` and `PathArguments`.
- `PathArguments` is `None`, `AngleBracketed`, or `Parenthesized`.
- `GenericArgument` covers lifetime, type, const, assoc type, assoc const, and constraint.
- `AngleBracketedGenericArguments`, `ParenthesizedGenericArguments`, `AssocType`, `AssocConst`, `Constraint`, and `QSelf` model path substructures.
- `Path::is_ident`, `get_ident`, and `require_ident` validate single-ident paths.

## Control flow
`Path::parse` calls `parse_helper`, which parses the first segment and then `parse_rest`. `parse_mod_style` accepts only argument-free module-style paths. `qpath` handles `<T as Trait>::Item` and `<T>::Item`, building `QSelf.position` relative to merged path segments. Generic arguments first parse lifetimes/consts/types, then reinterpret simple type paths followed by `=` or `:` as associated bindings or constraints.

## Dependencies
It depends on expressions, type bounds, identifiers, lifetimes, literals, `Punctuated`, tokens, and type/return-type parsers.

## Integration points
Paths are consumed by pattern parsing, visibility restrictions, statement macro detection, expression/type parsers outside this subset, and printing helpers for expression/mod/as-written path styles.

## Risks
Ambiguity around `<`, `:: <...>`, const generic arguments, associated constraints, and qself segment positions is high. Feature-gated `full` support changes constraint and const-block behavior.

## Test/build signals
Doctests cover `is_ident` and module-style parsing. Printing is gated and includes path-style-specific behavior, including turbofish and QSelf formatting.

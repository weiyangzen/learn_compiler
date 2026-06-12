# Research: sources/linux/rust/syn/derive.rs

## Purpose

This file defines the AST accepted by `proc_macro_derive` entry points: a top-level `DeriveInput` and its struct, enum, or union data payload. It also parses derive input syntax and prints it back to tokens.

## Important APIs and Data Structures

- `DeriveInput` stores outer attributes, visibility, identifier, generics, and `Data`.
- `Data` distinguishes `Struct`, `Enum`, and `Union`.
- `DataStruct` stores the `struct` token, `Fields`, and optional semicolon.
- `DataEnum` stores the `enum` token, braces, and comma-punctuated `Variant` list.
- `DataUnion` stores the `union` token and named fields.
- Parsing helpers `data_struct`, `data_enum`, and `data_union` separate shared item-head parsing from data-body parsing.

## Control Flow

`Parse for DeriveInput` reads outer attributes and visibility, then uses one-token lookahead to choose `struct`, `enum`, or `union`. For each kind, it parses the keyword, identifier, generics, then delegates to a helper that returns the where clause and body data. The helper result is merged back into `Generics` by replacing `where_clause`.

`data_struct` handles Rust's ordering variations: where clause before braced fields, tuple fields before optional where clause and required semicolon, named fields, and unit structs with semicolons. `data_enum` and `data_union` parse an optional where clause followed by braced contents. Printing mirrors the selected `Data` case and carefully places where clauses around tuple fields versus named/unit bodies.

## Dependencies

The module depends on `Attribute`, `Fields`, `FieldsNamed`, `Variant`, `Generics`, `WhereClause`, `Ident`, `Punctuated`, `Visibility`, and token definitions. Printing depends on attribute filtering, `TokensOrDefault`, and `quote::ToTokens`.

## Integration Points

`DeriveInput` is the main public type consumed by derive macros via `parse_macro_input!`. The data payload reuses field and variant structures from `data.rs`, and generic handling integrates with `generics.rs` through `split_for_impl` and where-clause placement. The enum and union helpers are also shaped for reuse by other item parsers in the crate.

## Risks

Where-clause placement is subtle for tuple structs: parsing allows `struct S<T>(T) where T: Copy;`, while printing must put the where clause after the tuple fields. Any changes here risk breaking round-trips. `DataUnion` requires named fields, so grammar changes around unions would need coordinated updates in `data.rs`. The `Data` enum is central to derive macro users, so variant or field changes are semver-sensitive.

## Test and Build Signals

Useful tests parse and print struct, tuple struct, unit struct, enum, and union derive inputs with attributes, visibility, generics, and where clauses. Build coverage should include the `derive`, `parsing`, and `printing` feature combinations. Derive macro examples using `parse_macro_input!(input as DeriveInput)` are strong integration signals.

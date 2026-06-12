# Research: sources/linux/rust/syn/data.rs

## Purpose

This file models Rust data fields and enum variants used by structs, tuple structs, enum variants, and derive input. It also provides parsing and printing implementations for variants and fields when the relevant features are enabled.

## Important APIs and Data Structures

- `Variant` stores outer attributes, the variant identifier, its `Fields`, and an optional discriminant expression.
- `Fields` is a syntax tree enum with `Named`, `Unnamed`, and `Unit` cases.
- `FieldsNamed` and `FieldsUnnamed` store delimiter tokens and comma-punctuated `Field` lists.
- `Field` stores attributes, visibility, field mutability, optional identifier, optional colon, and type.
- `Fields::iter`, `iter_mut`, `len`, `is_empty`, and `members` provide uniform access over named, unnamed, and unit fields.
- `Members` yields `Member::Named` for named fields and `Member::Unnamed(Index)` for tuple fields.

## Control Flow

The non-feature-gated API is mostly data definition and iterator adaptation. Parsing for `Variant` reads attributes, discards a parsed visibility, parses the identifier, selects named, unnamed, or unit fields from delimiters, and optionally parses a discriminant. Under non-`full` parsing, discriminants fall back to scanned verbatim expressions if normal expression parsing fails. Named and unnamed field parsers share the same `Field` representation but differ in whether they require an identifier and colon.

Printing emits attributes, visibility where applicable, fields, and discriminants in source order. `FieldsNamed` and `FieldsUnnamed` surround their punctuated fields with their stored delimiters. `Field` printing uses `TokensOrDefault` for colon recovery when an identifier exists.

## Dependencies

This module depends on `Attribute`, expression types (`Expr`, `Member`, `Index`), `Ident`, `Punctuated`, `FieldMutability`, `Visibility`, tokens, and `Type`. Parsing uses `IdentExt`, speculative parsing in non-`full` mode, `scan_expr`, and `verbatim` fallback. Printing depends on `quote::ToTokens`, `TokenStreamExt`, and `TokensOrDefault`.

## Integration Points

`Fields` and `Field` are reused by `derive.rs` for `DataStruct`, `DataUnion`, and `DataEnum` variants. `Fields::members` is a derive-author convenience used to generate uniform field access for both named and tuple structs. The module also integrates with expression field access through the shared `Member` and `Index` types from `expr.rs`.

## Risks

Variant parsing currently parses and ignores visibility, which matches Rust enum variant grammar expectations but may surprise maintainers reading the AST construction path. Non-`full` discriminant parsing is intentionally approximate and can produce `Expr::Verbatim`, so consumers must not assume all discriminants have a rich expression AST. Tuple-field span selection for generated `Index` values depends on parsing and printing feature availability.

## Test and Build Signals

Relevant signals include parsing tests for named, unnamed, unit, and discriminant variants; derive tests that use `Fields::members`; and quote round-trip tests for fields with attributes, visibility, and optional colons. Feature matrix builds should include `derive` without `full`, because discriminant fallback behavior differs there.

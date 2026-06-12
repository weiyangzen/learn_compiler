# Research: sources/linux/rust/syn/meta.rs

## Purpose

This file provides utilities for parsing conventional structured attribute content, such as `#[tea(kind = "EarlGrey", hot, with(sugar))]`. It exposes a parser factory for attribute macro arguments, the `ParseNestedMeta` context passed to user logic, and the internal loop for comma-separated nested meta paths.

## Important APIs/Data Structures

- `parser(logic)` returns an `impl Parser<Output = ()>` suitable for `parse_macro_input!(args with ...)` in `proc_macro_attribute` functions.
- `ParseNestedMeta<'a>` is a non-exhaustive context with `path: Path` and `input: ParseStream<'a>` for the remaining tokens after the parsed path.
- `ParseNestedMeta::value()` consumes `=` and returns the same input stream for parsing a value.
- `ParseNestedMeta::parse_nested_meta(logic)` parses parenthesized nested structured content and recursively applies the same meta convention.
- `ParseNestedMeta::error(msg)` builds an error spanning from the first path segment through the previous parsed token.
- `parse_nested_meta(input, logic)` is the crate-visible loop over comma-separated properties.
- `parse_meta_path(input)` parses a path that accepts keywords as identifiers and gives tailored errors for empty, literal, or other unexpected starts.

## Control Flow

- `parser` returns success immediately for empty input; otherwise it calls `parse_nested_meta`.
- `parse_nested_meta` repeatedly parses a meta path, invokes user logic with `ParseNestedMeta { path, input }`, then consumes an optional comma and allows a trailing comma.
- Nested list parsing uses `parenthesized!` to obtain the content stream, then recursively calls the same loop.
- Path parsing accepts an optional leading `::`, an initial `Ident::parse_any`, and repeated `:: ident` segments.
- Error construction uses the starting path segment span and `input.cursor().prev_span()` to cover the path plus any value already consumed by user logic.

## Dependencies

- Uses `crate::error::{Error, Result}`, `crate::ext::IdentExt`, `crate::lit::Lit`, `crate::parse::{ParseStream, Parser}`, `crate::path::{Path, PathSegment}`, and `crate::punctuated::Punctuated`.
- Uses `proc_macro2::Ident` and `std::fmt::Display`.
- Relies on parser macros such as `parenthesized!` and token types like `Token![=]`, `Token![,]`, and `Token![::]`.

## Integration Points

- Exposed as `syn::meta` when `parsing` and `full` or `derive` are enabled.
- Complements `Attribute::parse_nested_meta`; the file docs warn that `Attribute::parse_nested_meta` should be preferred when a full `Attribute` is available because it preserves delimiter spans better.
- Attribute macros use `parser` with `parse_macro_input!` for the argument token stream passed by rustc.
- The parsed `Path` and exposed `ParseStream` let user code decide whether a property is a flag, key-value pair, or nested list.

## Risks

- This parser only targets Rust's conventional structured attribute grammar. Arbitrary tokens inside parentheses should be parsed manually rather than through `parse_nested_meta`.
- Using `parser` for an existing `Attribute` can produce worse delimiter diagnostics because rustc hides surrounding delimiter spans for attribute macro arguments.
- User logic must consume exactly the expected tokens for each property. Leaving unexpected tokens before the comma causes later comma parsing errors.
- `parse_meta_path` accepts keywords as path segments, which is necessary for attributes but can surprise code expecting ordinary Rust path restrictions.

## Test/Build Signals

- Tests should cover flags, key-value properties, nested lists, trailing commas, keyword paths, leading colons, empty input, unexpected literals, unsupported properties, and span coverage from `ParseNestedMeta::error`.
- Build requires `parsing` plus either `full` or `derive`; examples should include `parse_macro_input!(args with syn::meta::parser(...))` and `Attribute::parse_nested_meta`.

# Research: sources/linux/rust/syn/lifetime.rs

## Purpose

This file defines the `Lifetime` syntax node for Rust lifetime names such as `'a`. It provides construction, span access and mutation, display, equality/order/hash behavior, parsing support, lookahead support, and token printing.

## Important APIs/Data Structures

- `Lifetime` stores the apostrophe span separately from the identifier: `apostrophe: Span` and `ident: proc_macro2::Ident`.
- `Lifetime::new(symbol, span)` constructs a lifetime from a string and span, validating that the string starts with `'`, is not just `'`, and has an identifier body accepted by `ident::xid_ok`.
- `Lifetime::span()` joins the apostrophe and ident spans when possible; `set_span()` applies a span to both stored pieces.
- `Display`, `Clone`, `PartialEq`, `Eq`, `PartialOrd`, `Ord`, and `Hash` are implemented, with comparison and hashing based on `ident`.
- A hidden `Lifetime(TokenMarker)` function supports `lookahead.peek(Lifetime)` when parsing is enabled.
- `Parse for Lifetime` reads a lifetime directly from the cursor; `ToTokens` emits a joint apostrophe punct followed by the identifier.

## Control Flow

- Manual construction validates the symbolic form first, then creates the ident without the leading apostrophe.
- Parsing uses `input.step` and `cursor.lifetime()`, returning a cursor error with `expected lifetime` on failure.
- Printing creates a `Punct` for `'` with `Spacing::Joint`, sets its span to `apostrophe`, appends it, then appends the ident.

## Dependencies

- Uses `proc_macro2::{Ident, Span}` for token identity and spans.
- Uses `std` traits for display, ordering, and hashing.
- Depends on `crate::ident::xid_ok` for validation, `crate::lookahead` for hidden token marker construction, `crate::parse::{Parse, ParseStream}` for parsing, and `quote` for printing.

## Integration Points

- Re-exported from `lib.rs` as `syn::Lifetime`.
- Used by generics, bounds, references, and item receivers, including `Receiver::lifetime()` in `item.rs`.
- Implements the sealed lookahead token pattern so parsers can call `input.peek(Lifetime)` and `lookahead.peek(Lifetime)`.
- The separated apostrophe and identifier spans allow diagnostics and token output to preserve original location fidelity.

## Risks

- `Lifetime::new` panics on invalid input rather than returning `Result`, so callers must validate or supply trusted strings.
- Equality, ordering, and hashing ignore apostrophe span and compare only the identifier, which is correct for semantic identity but not for span-sensitive caches.
- `span()` falls back to the apostrophe span when `Span::join` fails, so diagnostics may be narrower for disjoint spans.

## Test/Build Signals

- Tests should cover valid and invalid construction, display output, span mutation, parsing success/failure, lookahead integration, and token printing with joint apostrophe spacing.
- Build coverage should include `parsing`, `printing`, and trait-impl configurations using clone/extra trait expectations from downstream modules.

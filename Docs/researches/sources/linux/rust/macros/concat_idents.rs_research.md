# Research: sources/linux/rust/macros/concat_idents.rs

## Purpose
This file implements the `concat_idents!` procedural macro helper used by the kernel macro crate. It concatenates two identifiers into one identifier while preserving the span of the second input for diagnostics and name resolution.

## Important APIs/Data Structures
`Input` is the parsed macro shape: `Ident, Token![,], Ident`. The public helper function within the crate is `concat_idents(Input) -> TokenStream`, which returns a single `TokenTree::Ident`.

## Control Flow
Parsing requires exactly two identifiers separated by a comma. Expansion formats the first and second identifiers into one string, creates a new `proc_macro2::Ident` with `b.span()`, and returns it as a token stream. All argument validation is delegated to `syn` parsing and `Ident::new`.

## Dependencies
The code depends on `proc_macro2::{Ident, TokenStream, TokenTree}` for output construction and `syn::{Parse, ParseStream, Result, Token}` for input parsing. It is called from `macros/lib.rs` through the public `#[proc_macro] pub fn concat_idents`.

## Integration Points
Kernel declarative macros use this macro when they need to reference generated bindgen constants with a stable prefix and caller-provided suffix. The macro's span choice is important because the second identifier usually comes from user input.

## Risks
Only two identifiers are supported; literals, paths, lifetimes, and more complex token sequences are intentionally rejected. Concatenation can produce an invalid identifier if the combined string is not accepted by `Ident::new`, causing a macro panic rather than a custom diagnostic. Name resolution is sensitive to the span of the second argument.

## Test/Build Signals
The macro is documented through the public wrapper in `macros/lib.rs`. Build validation comes from compiling macro invocations that compare generated names against existing constants.

# Research: sources/linux/rust/quote/to_tokens.rs

## Purpose
This file defines the central `ToTokens` trait and built-in implementations for values that can be interpolated into `quote!`.

## Important APIs/data structures
`ToTokens` requires `to_tokens(&self, &mut TokenStream)` and provides default `to_token_stream` and `into_token_stream`. Implementations cover references, `Cow`, `Box`, `Rc`, `Option`, strings, integer and float primitives, `char`, `bool`, `CStr`, `CString`, proc_macro2 `Group`, `Ident`, `Punct`, `Literal`, `TokenTree`, and `TokenStream`.

## Control flow
Wrapper types delegate to their contents. `Option` emits tokens only for `Some`. Strings become string literals, numeric primitives become suffixed literals, booleans become call-site identifiers `true` or `false`, C strings become C string literals, and proc_macro2 token types append clones. `TokenStream` extends the destination with itself as a single stream and returns itself from `into_token_stream`.

## Dependencies
The file depends on `TokenStreamExt`, `alloc::borrow::Cow`, `alloc::rc::Rc`, `core::iter`, `std::ffi::{CStr, CString}`, and proc_macro2 token types.

## Integration points
`quote!` interpolation calls `ToTokens::to_tokens` for `#var`. Syn syntax nodes implement this trait in their printing modules. `TokenStreamExt` is the recommended helper for custom implementations.

## Risks
Primitive integer interpolation emits suffixed literals such as `0usize`, which is not always valid for tuple field indices; callers need specialized types like `syn::Index` when syntax requires unsuffixed literals. Float constructors panic for NaN or infinity through proc_macro2 literal APIs.

## Test/build signals
The trait documentation includes an implementation example. Quote macro examples and syn printing are broad compile-time and runtime signals for implementation correctness.

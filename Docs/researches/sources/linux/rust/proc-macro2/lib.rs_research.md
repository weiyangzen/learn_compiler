# Research: sources/linux/rust/proc-macro2/lib.rs

## Purpose
This is the public crate root for the vendored `proc-macro2` API. It exposes token streams, token trees, spans, groups, identifiers, punctuation, literals, delimiters, and token-stream iterators while hiding whether the implementation is backed by compiler `proc_macro` types or by the local fallback implementation.

## Important APIs/data structures
Key public types are `TokenStream`, `LexError`, `Span`, `TokenTree`, `Group`, `Delimiter`, `Punct`, `Spacing`, `Ident`, and `Literal`. Each wrapper stores an `imp::*` implementation value and, for most types, `ProcMacroAutoTraits` to shape auto-trait behavior. Public constructors include `TokenStream::new`, `Span::call_site`, `Span::mixed_site`, `Group::new`, `Punct::new`, `Ident::new`, `Ident::new_raw`, and many `Literal::*` constructors. Conversions cover `FromStr`, `From<TokenTree>`, collection through `FromIterator`, and optional `proc_macro::TokenStream` interop under the `proc-macro` feature.

## Control flow
At compile time, `imp` is selected as either `fallback` or `wrapper.rs` depending on `wrap_proc_macro`. Runtime methods are mostly thin forwarding layers into `imp`, then rewrap results into public types. `TokenStream::from_str` delegates to `imp::TokenStream::from_str_checked`. Token inspection and mutation route through enum dispatch in `TokenTree::span` and `TokenTree::set_span`. `token_stream::IntoIter` wraps the implementation iterator and yields public `TokenTree` values.

## Dependencies
The file depends on local `marker`, `parse`, `probe`, `rcvec`, `fallback`, `extra`, and conditional `location` modules. It also depends on `alloc`, `std::error::Error`, `std::ffi::CStr`, `core` formatting, hashing, ordering, ranges, and optional `proc_macro`.

## Integration points
This root is the API consumed by `quote` and `syn` in the nearby vendored Rust sources. Its hidden `_new` and `_new_fallback` constructors bridge parser/fallback internals to public wrappers. `Span` location methods integrate with build-script probe results through the selected implementation. Kernel build integration is hinted by the `CONFIG_RUSTC_VERSION_TEXT` comment for fixdep.

## Risks
Mixed compiler/fallback values are intentionally not interchangeable; `wrapper.rs` panics on mismatches. Span-location APIs are feature and toolchain sensitive, so diagnostics can degrade to dummy locations. `Punct::new`, `Ident::new`, and float literal constructors panic on invalid inputs. `unsafe Literal::from_str_unchecked` is exposed only for quote and assumes prevalidated literal text.

## Test/build signals
Compile-time signals include `compile_error!` checks for mismatched semver-exempt and nightly-probe configuration. Many APIs are gated by `proc_macro_span`, `span_locations`, `wrap_proc_macro`, `super_unstable`, and Cargo features. Doctests in the crate docs exercise usage, identifier construction, and procedural macro conversion patterns.

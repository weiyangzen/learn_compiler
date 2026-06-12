# Research: sources/linux/rust/syn/custom_punctuation.rs

## Purpose

This file defines the exported `custom_punctuation!` macro and its helper macros. The macro lets downstream parsers introduce multi-character punctuation tokens that behave like Syn's built-in punctuation tokens for peeking, parsing, printing, span storage, default construction, cloning, and optional extra traits.

## Important APIs and Data Structures

- `custom_punctuation!(Ident, tokens...)` expands to a public token struct with a `spans` field whose type is computed from the punctuation length.
- The generated constructor-like function `Ident(spans)` accepts anything implementing `IntoSpans` for the computed span array and validates token length in strict mode.
- `impl_parse_for_custom_punctuation!` implements `CustomToken` and `Parse` when `parsing` is enabled.
- `impl_to_tokens_for_custom_punctuation!` implements `quote::ToTokens` when `printing` is enabled.
- `impl_clone_for_custom_punctuation!` implements `Copy` and `Clone` under `clone-impls`.
- `impl_extra_traits_for_custom_punctuation!` implements `Debug`, `Eq`, `PartialEq`, and `Hash` under `extra-traits`.
- `custom_punctuation_repr!`, `custom_punctuation_len!`, and `stringify_punct!` provide the internal span-array and textual-punctuation machinery.

## Control Flow

The top-level macro emits the token struct, a constructor function, and a private const block containing feature-gated trait implementations. Parsing delegates to `peek_punct` and `parse_punct` using the string produced by `stringify_punct!`. Printing delegates to `print_punct`, preserving the stored spans. The length helper operates in two modes: lenient mode returns zero for unrecognized token trees when computing the representation, while strict mode forces a validation path through `custom_punctuation_unexpected!`.

## Dependencies

The file depends on Syn's hidden `__private` export surface for standard traits, `Span`, token streams, `IntoSpans`, punctuation parsing/printing helpers, and `CustomToken`. The actual parse and print behavior is provided by `crate::token::{parsing, printing}` through reexports in `export.rs`. Macro expansion also relies on `proc_macro2::Span` semantics through the reexported span type.

## Integration Points

Generated custom tokens plug into `ParseBuffer::peek`, `ParseStream::parse`, `Punctuated`, and `quote!` interpolation. The macro is public API, but most helper macros are hidden implementation details used by the generated code. Feature gates align generated capabilities with the rest of Syn, so a token type may parse, print, clone, or implement extra traits only when the corresponding feature is enabled.

## Risks

The main risk is punctuation length accounting: an unsupported token tree silently contributes zero in representation computation but triggers strict validation in the generated constructor block. Adding new punctuation spellings must update `custom_punctuation_len!` consistently. Because trait implementations are feature-gated, downstream code can compile in one feature set but fail in another if it assumes parsing or printing traits always exist.

## Test and Build Signals

There are no local unit tests in this file. Useful signals are macro-expansion compile tests across feature combinations, parser tests using `input.peek(Custom)`, parse tests using `input.parse::<Custom>()`, and quote round-trip tests under `printing`. The examples in the documentation cover the intended parse and `Punctuated` usage pattern.

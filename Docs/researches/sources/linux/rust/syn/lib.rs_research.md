# Research: sources/linux/rust/syn/lib.rs

## Purpose

This file is the crate root for Syn. It declares crate-level documentation, feature flags, module layout, public re-exports, generated traversal modules, the hidden private export module, and high-level parse entry points. It is the integration surface that turns the individual parser/AST modules into the public `syn` API.

## Important APIs/Data Structures

- Public re-exports expose major AST nodes such as attributes, derive data, expressions, generics, identifiers, items, lifetimes, literals, macros, operators, patterns, paths, restrictions, statements, and types.
- Public modules include `token`, `buffer`, `ext`, `meta`, `parse`, `punctuated`, and `spanned`, gated by feature combinations.
- Generated traversal modules under `gen` expose `fold`, `visit`, and `visit_mut` when their features are enabled, plus generated clone/debug/eq/hash impl modules for trait features.
- `parse<T>`, `parse2<T>`, `parse_str<T>`, and `parse_file` are the crate-level parsing entry points.
- `__private` re-exports internal support from `export.rs` for macros and generated code, and is explicitly not public API.

## Control Flow

- The crate starts with documentation and lint configuration, then conditionally imports `proc_macro` and defines modules behind feature gates.
- Re-exports are grouped near each module declaration so feature-gated API exposure follows module availability.
- `parse<T>` delegates `proc_macro::TokenStream` parsing to `parse::Parser::parse(T::parse, tokens)` and enforces full input consumption through the parser infrastructure.
- `parse2<T>` does the same for `proc_macro2::TokenStream`; `parse_str<T>` parses source strings with call-site hygiene.
- `parse_file` strips a Unicode BOM, preserves a leading shebang unless it is an inner attribute (`#![...]`), then parses a `File` with `parse_str` and stores the shebang.

## Dependencies

- External dependencies visible here are `proc_macro` under the `proc-macro` feature and `proc_macro2` through downstream module APIs.
- Internal dependencies are the entire Syn module graph: `attr`, `bigint`, `buffer`, `classify`, `data`, `derive`, `error`, `expr`, `file`, `generics`, `ident`, `item`, `lifetime`, `lit`, `lookahead`, `mac`, `meta`, `op`, `parse`, `pat`, `path`, `precedence`, `print`, `punctuated`, `restriction`, `span`, `stmt`, `ty`, and helpers.
- Feature gates control almost every public surface: `derive`, `full`, `parsing`, `printing`, `proc-macro`, `fold`, `visit`, `visit-mut`, `clone-impls`, and `extra-traits`.

## Integration Points

- Downstream users enter the crate through this file's re-exports rather than by naming private modules directly.
- `parse_file` integrates `whitespace::skip`, `parse_str`, and `File` parsing to handle source-file-only concerns that token-stream parsing does not cover.
- Traversal modules generated under `gen` integrate with every syntax tree type by exposing visitor/folder traits.
- The macros module is imported with `#[macro_use]`, so AST definition macros are available to all submodules declared afterward.
- `extern crate self as syn` allows generated code and doctests to refer to the crate as `syn` consistently.

## Risks

- Feature-gating mistakes can expose a re-export without its backing module or hide a type needed by a valid feature combination.
- Public API stability depends on this file preserving names, doc cfgs, and re-export paths. Moving or renaming re-exports is a downstream breaking change.
- `parse_file`'s shebang/BOM logic is source-string specific; changing it can regress parsing of executable Rust scripts or files with inner attributes at the top.
- The crate permits many Clippy lints globally; new code must rely on tests and review more than lint noise to catch style or logic errors.

## Test/Build Signals

- Important build signals are `cargo check` across feature combinations, especially default features, `full`, `derive`, `parsing`, `printing`, traversal features, and no-default-feature subsets.
- Doctests exercise the extensive crate-level examples for derive macros, parsing, spans, and traversal APIs.
- Parser entry points should be tested for full-consumption errors, token-stream parsing, string parsing hygiene, BOM removal, shebang preservation, and `#![...]` non-shebang handling.

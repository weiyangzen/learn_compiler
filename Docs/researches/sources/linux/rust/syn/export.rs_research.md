# Research: sources/linux/rust/syn/export.rs

## Purpose

This file defines Syn's hidden internal reexport surface used by generated macro code. It gives macros stable `$crate::__private` paths to standard traits, primitive aliases, proc-macro types, quote traits, span conversion, and token parsing/printing helpers.

## Important APIs and Data Structures

- Reexports standard traits and macros such as `Clone`, `Copy`, `Default`, `Debug`, `Eq`, `PartialEq`, `Hash`, `Hasher`, `concat`, and `stringify`.
- Reexports `Option::{Some, None}` and `Result::{Ok, Err}` for macro-generated code.
- Defines aliases for `Formatter`, `FmtResult`, primitive `bool` and `str`, `proc_macro2::Span`, and `proc_macro2::TokenStream`.
- Feature-gated exports expose quote traits, group parsers, `parse_quote`, punctuation parse/print helpers, `CustomToken`, and proc-macro `TokenStream`.
- `private(pub(crate) ())` is a hidden marker type.

## Control Flow

The file contains no runtime control flow. It is a collection of feature-gated reexports and type aliases used during macro expansion and downstream compilation.

## Dependencies

The module depends on the Rust standard library, `proc_macro2`, `quote` under `printing`, `proc_macro` under `proc-macro`, and internal modules including `group`, `span`, `parse_quote`, and `token`.

## Integration Points

Macros such as `custom_punctuation!` and other generated AST/token code use `$crate::__private` to avoid requiring downstream crates to import implementation details. This also protects macro expansions from local names shadowing standard traits or primitives in user code.

## Risks

Although marked hidden, this surface is effectively part of macro expansion compatibility. Removing or renaming an export can break generated code or downstream macro invocations. Feature gates must stay aligned with the helper macros that reference these names; otherwise a macro may expand to unavailable paths.

## Test and Build Signals

The primary signal is successful compilation of macro-generated code across feature sets. Tests that expand custom keywords, custom punctuation, parse quote usage, and printing should indirectly exercise this file. Minimal-feature builds are especially important because many exports are gated.

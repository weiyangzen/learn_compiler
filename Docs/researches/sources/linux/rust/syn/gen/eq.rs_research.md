# Research: sources/linux/rust/syn/gen/eq.rs

## Purpose

This generated file provides `Eq` and `PartialEq` implementations for Syn AST node types. It is part of the `syn-internal-codegen` output and is explicitly not intended for manual editing. Its main role is to support the `extra-traits` surface by allowing syntax tree values to be compared structurally when the relevant Syn feature set is enabled.

The comparison model is structural but syntax-aware: fields that represent meaningful AST content are compared recursively, enum variants compare equal only when they are the same variant, and punctuation or delimiter tokens often compare by presence or variant rather than source span. Token streams are compared through `crate::tt::TokenStreamHelper` or, for literal verbatim tokens, through stringification.

## Important APIs and Data Structures

- `impl Eq for crate::<Node>` marks AST nodes as having total equality semantics whenever their `PartialEq` implementation is available.
- `impl PartialEq for crate::<Node>` provides field-by-field equality for structs and variant-by-variant equality for enums.
- `crate::tt::TokenStreamHelper` is imported under `derive` or `full` and is used to compare `proc_macro2::TokenStream`-like payloads in macro and verbatim nodes.
- Feature gates decide which AST families participate:
  - `#[cfg(any(feature = "derive", feature = "full"))]` covers nodes usable in derive parsing and full parsing.
  - `#[cfg(feature = "derive")]` covers derive input/data nodes.
  - `#[cfg(feature = "full")]` covers full Rust item, statement, pattern, and expression forms.
  - `#[cfg_attr(docsrs, doc(cfg(feature = "extra-traits")))]` documents these impls as belonging to the `extra-traits` feature surface.

Representative data structures covered include `Abi`, `Attribute`, `Expr`, `Field`, `File`, `GenericArgument`, `Item`, `Lit`, `Macro`, `Pat`, `Path`, `Type`, `UseTree`, `Visibility`, and `WherePredicate`.

## Control Flow

The file has no runtime dispatcher beyond individual `eq` methods. Struct-like nodes compare a boolean conjunction of their semantically relevant fields, for example attributes, identifiers, generics, expressions, fields, bounds, or optional defaults.

Enum-like nodes use `match (self, other)` and return true only for matching variants. Variants with payloads delegate to payload equality. Token-only variants such as many binary operators, unary operators, mutability markers, delimiters, and visibility/public markers usually compare equal when the variant shape matches, ignoring the concrete token span.

There are special cases:

- `crate::Expr`, `crate::Type`, `crate::Pat`, `crate::Item`, and other large enums include per-variant branches, with some branches compiled only under `full`.
- `crate::Macro`, macro-bearing items, and verbatim enum variants compare token streams through `TokenStreamHelper`.
- `crate::Lit::Verbatim` compares `to_string()` output.
- Literal wrapper types such as `LitByte`, `LitByteStr`, `LitCStr`, `LitChar`, `LitFloat`, `LitInt`, and `LitStr` receive `Eq` impls here while their `PartialEq` impls are expected from their underlying definitions.

## Dependencies

This file depends on the AST type definitions exposed through `crate::*`, plus equality implementations for their fields. Important dependencies include:

- `crate::tt::TokenStreamHelper` for token-stream comparison.
- Standard library traits `Eq` and `PartialEq`.
- Feature configuration from the Syn crate, especially `derive`, `full`, and the documented `extra-traits` surface.
- `proc_macro2` indirectly through token streams embedded in Syn nodes.

Because it is generated, it also depends on the code generator staying synchronized with the AST definitions. New fields or variants in the source AST must be reflected here or equality semantics will become incomplete or fail to compile.

## Integration Points

The impls integrate with any consumer code that compares Syn AST nodes directly, such as tests, derive macro analysis, caching, transformation validation, or snapshot-style assertions. The file is likely included from Syn's crate module graph only when the `extra-traits` implementation set is enabled.

It is tightly coupled to neighboring generated support files under `sources/linux/rust/syn/gen/`, including `clone.rs`, `debug.rs`, `hash.rs`, `fold.rs`, `visit.rs`, and `visit_mut.rs`, which provide parallel generated trait surfaces over the same AST model.

The `TokenStreamHelper` integration is important for macros and verbatim syntax because raw `proc_macro2::TokenStream` equality is not used directly throughout the AST equality layer.

## Risks

- Manual edits are fragile because the file is generated and may be overwritten by `syn-internal-codegen`.
- Equality intentionally ignores spans for many token fields. This is appropriate for AST semantic comparison but risky if a caller expects source-location-sensitive equality.
- Token-stream equality depends on `TokenStreamHelper` behavior or stringification in the `Lit::Verbatim` case; formatting-normalized token equality may not match all caller expectations.
- Feature gates must stay aligned with the AST type availability. A misplaced `cfg` can produce missing impls or references to unavailable variants.
- Adding an AST field without regenerating this file can silently omit semantic comparison if the stale generated file still compiles, or cause compile failures if the struct construction and impls no longer match.

## Test and Build Signals

Useful signals are compile-time rather than local runtime logic:

- Build Syn with `extra-traits` plus `derive` to validate derive-only and shared AST equality impls.
- Build with `extra-traits` plus `full` to validate full AST equality branches, especially full-only enum variants.
- Build documentation with `docsrs`-style cfg handling to confirm `doc(cfg(feature = "extra-traits"))` annotations remain valid.
- Tests that parse equivalent syntax trees and compare them directly exercise the recursive field equality and token-stream helper paths.
- Tests comparing nodes with different spans but identical syntax should confirm the intended span-insensitive equality behavior.


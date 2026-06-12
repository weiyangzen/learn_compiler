# Research: sources/linux/rust/syn/gen/hash.rs

## Purpose

This generated file provides `std::hash::Hash` implementations for syn AST node types. It belongs to the `syn-internal-codegen` output and is explicitly not intended for hand editing. The implementations support syn's `extra-traits` surface by making AST nodes structurally hashable when the relevant feature gates are active.

## Important APIs/Data Structures

- `impl Hash for crate::*` is the central API pattern. Each implementation receives a generic `H: Hasher` and writes either child fields or enum discriminants into the hash state.
- `std::hash::{Hash, Hasher}` supplies the trait contract and the `state.write_u8(...)` discriminant writes used for enums.
- `crate::tt::TokenStreamHelper` is imported under `derive` or `full` and wraps token streams for hash support in `Verbatim` variants and macro token payloads that otherwise are not directly hashed through ordinary AST fields.
- Feature-gated AST families are split between `#[cfg(feature = "derive")]`, `#[cfg(feature = "full")]`, and `#[cfg(any(feature = "derive", feature = "full"))]`. Derive-only structures include `Data`, `DataEnum`, `DataStruct`, `DataUnion`, and `DeriveInput`; full-only structures include statements, items, pattern forms, blocks, `File`, and use-tree nodes.
- Major enum data structures include `Expr`, `Type`, `Pat`, `Item`, `Lit`, `GenericArgument`, `Fields`, `UseTree`, `Visibility`, `ReturnType`, `WherePredicate`, operators, mutability markers, and delimiter/style enums.

## Control Flow

Struct-like AST nodes hash fields in a fixed declaration order. For example, expression nodes commonly hash attributes first, then child expressions, operators, type fields, labels, blocks, or optional suffix fields. Containers such as `Punctuated`, `Option`, `Vec`, boxed nodes, and token options rely on their own `Hash` implementations.

Enum implementations use `match self`, write a small `u8` tag for the active variant, and then hash the payload when one exists. This gives variants distinct hashes even if their payloads would otherwise hash identically. Large enums such as `crate::Expr` include `#[cfg(feature = "full")]` arms for variants unavailable in derive-only builds and end with an unreachable fallback under `not(feature = "full")`.

Zero-data or syntax-token-only forms often hash either no fields or only a variant tag. Examples include marker-like nodes such as `TypeInfer`, `TypeNever`, and `UseGlob`, or enum variants whose token payload does not carry semantic structure beyond the variant already selected.

## Dependencies

- Standard library hashing traits are required unconditionally.
- AST types are accessed through `crate::*`, so the file depends on the rest of syn's type definitions being compiled with compatible feature flags.
- Token-stream hashing depends on `crate::tt::TokenStreamHelper`.
- Documentation cfg annotations depend on `docsrs` only for generated docs metadata and do not affect runtime behavior.

## Integration Points

This file is integrated wherever syn exposes extra trait implementations for parsed syntax nodes. Downstream consumers can place AST nodes in hash maps, compute structural fingerprints, or compare cached analysis keys when `extra-traits` and the right AST feature set are enabled.

It must stay synchronized with the AST definitions and generated sibling trait files. Adding, removing, or reordering AST enum variants or fields requires regenerated hash logic so every variant remains covered and the structural hash matches the public node shape.

The implementation intentionally includes syntax-bearing fields in many places, such as attributes, punctuation options, visibility, generics, discriminants, mutability markers, delimiters, and macro delimiters. Consumers should treat the hash as a representation of syn's AST shape, not a normalized Rust semantic identity.

## Risks

- Manual edits are fragile because the file is generated; changes will be overwritten and may desynchronize from the generator or AST definitions.
- Hash output stability is not an external compatibility guarantee. Variant tag numbering is generated from current enum order, so regeneration or upstream AST changes can alter hashes.
- Feature gates are part of correctness. A visitor or consumer compiled with `derive` only cannot assume full-only nodes participate in hashing.
- Token handling is selective. Some token stream payloads are wrapped through `TokenStreamHelper`, while many punctuation tokens are represented only through optional fields or not represented when they are marker-only. This is appropriate for syn's traits but risky if used as a lexical-preservation hash.
- Recursive AST structures hash recursively and can be expensive for very large syntax trees.

## Test/Build Signals

Useful build signals are feature-matrix compilation of syn with `extra-traits` plus `derive`, `full`, and both features together. The strongest direct checks are trait-bound tests that require `Hash` for representative derive-only, full-only, and shared AST nodes.

Regression tests should include enum-heavy nodes such as `Expr`, `Type`, `Pat`, `Item`, `Lit`, and `UseTree`; nodes with `Verbatim` token streams; and optional/punctuated field containers. Because this is generated code, source-level validation should also ensure the generator emits exhaustive matches under the current feature gates and that no manual checklist or generated-source edits were made.

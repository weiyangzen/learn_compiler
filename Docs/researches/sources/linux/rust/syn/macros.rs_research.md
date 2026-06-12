# Research: sources/linux/rust/syn/macros.rs

## Purpose

This file defines helper macros used across Syn to declare AST structs/enums, generate enum `From` and `ToTokens` impls, hide parsing helper symbols from rustdoc, validate macro invocation keywords, and expose concrete return types outside docs.rs.

## Important APIs/Data Structures

- `ast_struct!` declares AST structs. Its `#full` form emits the real struct only under `feature = "full"` and a phantom placeholder otherwise, with an unreachable `ToTokens` impl when printing without full.
- `ast_enum!` declares AST enums for full/derive-enabled syntax.
- `ast_enum_of_structs!` declares enum AST families whose variants wrap structs and automatically wires conversion and printing behavior.
- `ast_enum_of_structs_impl!` and `ast_enum_from_struct!` generate `From<Member> for Enum`, except for `Verbatim(TokenStream)` variants.
- `generate_to_tokens!` recursively builds a `quote::ToTokens` match that delegates wrapped variants to their inner node and prints unit variants as empty.
- `pub_if_not_doc!` makes hidden parsing helpers public normally but `pub(crate)` during rustdoc builds.
- `check_keyword_matches!` is a small guard that forces macros to be invoked with literal `pub`, `struct`, or `enum` markers.
- `return_impl_trait!` returns a concrete type normally and `impl Trait` in docs.rs output.

## Control Flow

- AST modules call these macros at type definitions. The macro expansion emits the actual Rust item plus conditional impls.
- `ast_enum_of_structs!` first emits the enum, then invokes conversion generation, then conditionally invokes token generation under `printing`.
- `generate_to_tokens!` processes variant lists recursively until it emits one `impl ToTokens` with all accumulated match arms.
- `pub_if_not_doc!` has two definitions selected by `cfg(all(doc, feature = "parsing"))` versus `cfg(all(not(doc), feature = "parsing"))`.

## Dependencies

- Expansion depends on downstream paths such as `::quote::ToTokens`, `::proc_macro2::TokenStream`, and `::std::marker::PhantomData`.
- It is imported at the crate root with `#[macro_use]`, making the macros available to later modules.
- Feature cfgs used here are `full`, `derive`, `printing`, `parsing`, `doc`, and `docsrs`.

## Integration Points

- Most AST definitions in `item.rs`, `lit.rs`, `mac.rs`, `op.rs`, and related modules are built through these macros.
- Generated `From` impls let callers and internal parsers convert concrete AST structs into syntax tree enums ergonomically.
- Generated `ToTokens` impls provide enum-level printing consistency without duplicating match logic in every module.
- `pub_if_not_doc!` supports token lookahead helper functions that must be callable in code but should not pollute public docs.

## Risks

- Macro-generated APIs are broad; changing expansion shape affects many syntax node definitions at once.
- The placeholder `#full` branch can compile code paths without the real fields, so feature-specific tests are needed to catch missing cfg assumptions.
- `generate_to_tokens!` unit-variant handling prints nothing. That is correct for currently intended variants but could be surprising for future enums.
- `check_keyword_matches!` only accepts hard-coded marker pairs; typo errors in macro invocation may appear as macro expansion failures rather than friendly diagnostics.

## Test/Build Signals

- Build matrix coverage is the main signal: `full`, no-`full`, `derive`, `parsing`, `printing`, rustdoc, and docs.rs-style cfgs all exercise different macro branches.
- AST enum tests should verify generated `From` impls and enum `ToTokens` delegation.
- Documentation builds should confirm `pub_if_not_doc!` hides helper functions without breaking internal parser references.

# Research: sources/linux/rust/syn/ty.rs

## Purpose
Defines Syn's Rust type syntax tree and the gated parsing/printing logic for type positions. It covers arrays, slices, tuples, bare function types, references, pointers, `impl Trait`, trait objects, macros, paths, inferred and never types, plus verbatim fallback for unsupported syntax.

## Important APIs/Data Structures
Core public nodes are `Type`, `TypeArray`, `TypeBareFn`, `TypePath`, `TypePtr`, `TypeReference`, `TypeTraitObject`, `TypeImplTrait`, `TypeTuple`, `ReturnType`, `Abi`, `BareFnArg`, and `BareVariadic`. Parsing APIs include `Parse for Type`, `Type::without_plus`, `ambig_ty`, `ReturnType::without_plus`, and specialized `Parse` impls. Printing APIs are `ToTokens` impls under `feature = "printing"`.

## Control Flow
`ambig_ty` is the central dispatcher: it forks the input, recognizes groups, lifetimes, parentheses, bare functions, paths/macros, `dyn`, arrays/slices, pointers, references, `!`, `impl`, `_`, and lifetime-led trait objects. Helper parsers enforce context-sensitive `+` restrictions, validate trait-object and impl-trait bounds, and use `verbatim::between` when accepted tokens cannot be represented structurally.

## Dependencies
Depends on Syn internals for attributes, expressions, generics, identifiers, lifetimes, macros, paths, punctuation, tokens, parsing streams, errors, and verbatim token recovery. It also depends on `proc_macro2::TokenStream`, `Span`, and `quote` when printing is enabled.

## Integration Points
This file is a type AST hub used by expression, item, generic, path, and macro parsing. Downstream crates match on `Type` variants, while Syn feature gates expose parsing and printing only when enabled. `ReturnType` and bare-function argument parsing integrate with signature handling.

## Risks
The main risk is grammar ambiguity: parenthesized bounds versus tuple/paren types, `+` precedence, invisible groups, qself paths, and macro invocations in type position. Adding Rust syntax can require a new `Type` variant or verbatim handling, and non-exhaustive matching is intentional. Bare `self` recovery deliberately emits verbatim for invalid function-pointer argument forms.

## Test/Build Signals
Build signals are feature-gated compilation under `parsing`, `printing`, `full`, and `derive`. Parser tests should cover grouped generics, `for<'a> fn`, trait object validation, `impl Trait` with capture/const bounds, one-element tuple printing, and unsupported syntax preserving tokens as `Type::Verbatim`.

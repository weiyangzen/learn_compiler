# Research: sources/linux/rust/syn/generics.rs

## Purpose

`generics.rs` defines Syn's AST representation, parsing, and printing support for Rust generic parameters, bounds, precise capture bounds, and where clauses. It is the central model for syntax such as `<T, 'a, const N: usize>`, `for<'a>`, `T: Trait + 'a`, `impl Trait + use<T>`, and `where T: Clone`.

## Important APIs/Data Structures

- `Generics`: stores optional `<` and `>` tokens, `params: Punctuated<GenericParam, Token![,]>`, and an optional `WhereClause`.
- `GenericParam`: enum for `LifetimeParam`, `TypeParam`, and `ConstParam`.
- `LifetimeParam`, `TypeParam`, `ConstParam`: hold attributes, identifiers or lifetimes, bounds, default values, and syntax tokens.
- Iterator wrappers: `lifetimes`, `lifetimes_mut`, `type_params`, `type_params_mut`, `const_params`, and `const_params_mut`.
- `make_where_clause`: creates an empty where clause on demand.
- `split_for_impl`: under `printing`, returns `ImplGenerics`, `TypeGenerics`, and `Option<&WhereClause>` for quote-based impl generation.
- `BoundLifetimes`, `TypeParamBound`, `TraitBound`, `TraitBoundModifier`, `PreciseCapture`, `CapturedParam`, `WhereClause`, `WherePredicate`, `PredicateLifetime`, and `PredicateType`.

## Control Flow

Parsing starts by recognizing optional angle-bracketed generics. The parser loops over attributes and uses lookahead to classify each parameter as lifetime, type, const, or underscore type parameter. Individual parsers then consume bounds, defaults, const expressions, and punctuation until delimiters such as `,`, `>`, `=`, `;`, braces, or where-clause boundary tokens are reached.

Bound parsing first accepts lifetimes, then full-mode precise capture `use<...>` when allowed, then optional parenthesized trait bounds. Trait-bound parsing handles optional `for<...>`, conditional or unconditional const bounds when allowed, `?` polarity, and parenthesized path arguments. Where-clause parsing distinguishes lifetime predicates from type predicates and uses `choose_generics_over_qpath` to reject reserved generic parameters on where clauses.

Printing mirrors Rust code-generation needs. `Generics`, `ImplGenerics`, `TypeGenerics`, and `PreciseCapture` print lifetimes before type and const parameters regardless of storage order. `ImplGenerics` omits defaults but keeps bounds; `TypeGenerics` omits bounds, attributes, and defaults. Const generic defaults are printed directly only when syntactically safe; otherwise they are wrapped in braces as error correction.

## Dependencies

The file depends on Syn AST support for attributes, expressions, identifiers, lifetimes, paths, punctuated lists, tokens, and types. Parsing depends on `Parse`, `ParseStream`, lookahead helpers, `IdentExt`, `verbatim`, delimiter macros, and path const-argument parsing. Printing depends on `quote::ToTokens`, `TokenStreamExt`, `TokensOrDefault`, attribute filtering, and full-mode expression fixup for const arguments. Optional trait implementations depend on `clone-impls` and `extra-traits`.

## Integration Points

`Generics` is embedded in many item, trait, impl, function, type, and derive AST nodes. `split_for_impl` is a common procedural macro integration point for generating `impl` blocks. `TypeParamBound`, `TraitBound`, and where predicates integrate with type parsing, path parsing, `visit_mut` traversal, and token printing. `choose_generics_over_qpath` is used by parsers that must resolve Rust's `<T>` ambiguity near impls and qualified paths.

## Risks

- Generic syntax is highly ambiguous; changes to `choose_generics_over_qpath` can break parsing of impl headers or qualified paths.
- Printing deliberately reorders lifetimes before other parameters, so callers must not assume printed order exactly mirrors parsed `params`.
- `TypeGenerics` and `ImplGenerics` intentionally drop defaults and selected metadata; using the wrong wrapper can generate invalid impls.
- Precise capture and const trait-bound handling is feature-gated and context-sensitive, so permissive parsing in the wrong context can accept invalid Rust.
- Const generic default printing must preserve valid syntax for complex expressions by adding braces when needed.

## Test/Build Signals

Build coverage should include `parsing`, `printing`, `full`, `derive`, `clone-impls`, and `extra-traits` combinations. Useful parser tests cover lifetimes with bounds, type defaults, const defaults, `where` lifetime and type predicates, `for<'a>` trait bounds, `?Sized`, parenthesized bounds, precise capture `use<...>`, and ambiguous `<T>::Assoc` cases. Printing tests should validate `split_for_impl`, turbofish output, omitted defaults, lifetime ordering, and braced const defaults.

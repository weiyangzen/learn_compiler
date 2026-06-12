# Research: sources/linux/rust/syn/item.rs

## Purpose

This file defines Syn's `full`-feature syntax tree for Rust items and associated items. It covers module-level `Item` variants, `use` trees, foreign items, trait items, impl items, function signatures, method receivers, C variadics, static mutability, and the reserved `ImplRestriction` placeholder. Under `parsing`, it implements item classification and parsing from `ParseStream`; under `printing`, it renders these AST nodes back into token streams.

## Important APIs/Data Structures

- `Item` is a non-exhaustive AST enum with variants for constants, enums, extern crates, functions, foreign modules, impls, macros, modules, statics, structs, traits, trait aliases, type aliases, unions, use declarations, and `Verbatim(TokenStream)`.
- `ItemConst`, `ItemEnum`, `ItemExternCrate`, `ItemFn`, `ItemForeignMod`, `ItemImpl`, `ItemMacro`, `ItemMod`, `ItemStatic`, `ItemStruct`, `ItemTrait`, `ItemTraitAlias`, `ItemType`, `ItemUnion`, and `ItemUse` hold parsed item fields, attributes, visibility, tokens, identifiers, generics, bodies, and semicolons.
- `UseTree` models `use` suffixes through `UsePath`, `UseName`, `UseRename`, `UseGlob`, and `UseGroup`.
- `ForeignItem`, `TraitItem`, and `ImplItem` are non-exhaustive enums with concrete function/static/type/const/macro structs plus `Verbatim`.
- `Signature` holds qualifiers, ABI, function token, name, generics, parenthesized `FnArg`s, optional `Variadic`, and `ReturnType`; `Signature::receiver()` returns the first receiver if the signature is method-like.
- `Receiver` represents `self`, `&self`, `&'a mut self`, or explicit `self: Type`, and reconstructs shorthand receiver type as `Self` or reference-to-`Self`; `Receiver::lifetime()` exposes the reference lifetime.
- `StaticMutability` represents `static mut` versus immutable static. `ImplRestriction` is an empty reserved enum.
- Conversion impls bridge `DeriveInput` and `Item::{Struct, Enum, Union}`.

## Control Flow

- Top-level `Parse for Item` first parses outer attributes, then `parse_rest_of_item` peeks through a fork after visibility to dispatch to item-specific parsers.
- `parse_rest_of_item` preserves unsupported-but-parseable forms as `Item::Verbatim`, including function declarations with semicolons, static declarations without values, const generics/where clauses in positions this subset does not model, macro 2.0 definitions, unsupported `use` crate-root grouping, const impls, and impls with visibility.
- `FlexibleItemType` centralizes parsing of type-like declarations whose grammar differs among free type aliases, foreign opaque types, trait associated types, and impl associated types. It supports optional bounds, optional definitions, optional defaultness, and where-clause placement variants.
- Function parsing uses `peek_signature`, `parse_signature`, and `parse_fn_args`. Receiver order is validated so `self` can appear only first and only once. Variadics are accepted by `parse_fn_args`, but only foreign signatures semantically use them.
- `parse_impl` decides between trait impl and inherent impl by parsing the first type/path and checking for `for`. It rejects negative inherent impls and returns `None` for unsupported verbatim cases when top-level parsing permits fallback.
- Module, trait, foreign module, function, and impl body parsers read inner attributes before parsing nested items or statements.
- Printing mirrors the AST: each `ToTokens` impl emits outer attributes, modifiers, structural tokens, inner attributes inside braced bodies, and children. `Receiver` printing checks whether its stored shorthand fields match `ty`; if not, it prints explicit `: ty`.

## Dependencies

- Core AST dependencies include `attr::Attribute`, `data::{Fields, FieldsNamed, Variant}`, `derive::{Data, DataEnum, DataStruct, DataUnion, DeriveInput}`, `expr::Expr`, `generics::{Generics, TypeParamBound}`, `ident::Ident`, `lifetime::Lifetime`, `mac::Macro`, `pat::{Pat, PatType}`, `path::Path`, `punctuated::Punctuated`, `restriction::Visibility`, `stmt::Block`, `token`, and `ty::{Abi, ReturnType, Type}`.
- Parsing depends on `attr::parsing`, `derive::parsing`, `generics::parsing`, `mac::parse_delimiter`, `parse::{Parse, ParseBuffer, ParseStream}`, `parse::discouraged::Speculative`, `verbatim`, and token lookahead helpers.
- Printing depends on `quote::{ToTokens, TokenStreamExt}`, `attr::FilterAttrs`, `path::printing::PathStyle`, `print::TokensOrDefault`, and `MacroDelimiter`.
- The whole module is gated by `full`; parsing and printing sections are additionally feature gated.

## Integration Points

- `lib.rs` re-exports the public item, associated item, signature, receiver, use-tree, and mutability types under `feature = "full"`.
- `File`, blocks, modules, traits, impls, and extern blocks rely on this parser to populate nested `Vec<Item>`, `Vec<TraitItem>`, `Vec<ImplItem>`, and `Vec<ForeignItem>`.
- `DeriveInput` integration lets parsed struct/enum/union items be converted to and from derive-oriented inputs.
- `Macro`, `LitStr`, `Path`, `Generics`, `Type`, `Expr`, `Pat`, `Fields`, and `Variant` are delegated parsers/printers for individual grammar components.
- `verbatim::between` is the compatibility escape hatch for grammar accepted by Rust or useful macro DSLs but not represented by concrete AST structs.

## Risks

- The dispatch parser is heavily lookahead-dependent; adding new Rust item syntax can be misclassified as an existing item, rejected with a misleading error, or preserved as `Verbatim`.
- Several concrete structs intentionally model only stable/common forms. Generic const items and associated consts, certain associated type forms, `safe` extern items, const impls, macro 2.0 definitions, and bodies in foreign items fall back to `Verbatim`.
- Attribute movement is subtle: parsers often parse attributes before dispatch, then later splice them into the chosen concrete node. Mistakes can drop or duplicate inner/outer attrs.
- `Receiver` stores both syntactic shorthand fields and a reconstructed `ty`; downstream mutation of `ty` can change printing from shorthand to explicit receiver form.
- `parse_impl` has special handling for path-like trait names and grouped types. Changes in `Type` parsing or qpath/generic disambiguation can affect impl classification.

## Test/Build Signals

- Build requires `feature = "full"` for this module, `parsing` for parser impls, and `printing` for `ToTokens`.
- Useful parser tests should cover top-level item dispatch, `Verbatim` fallback cases, receiver ordering, variadic args, trait aliases versus traits, nested inner attributes, foreign-item `safe`/body fallback, and `use` groups with crate-root paths.
- Round-trip printing tests should verify attribute placement, where-clause placement, receiver shorthand preservation, grouped `use` trees, and macro semicolon rules.
- Compile signals include feature-combination builds for `full + parsing`, `full + printing`, and `full + parsing + printing`, because large portions are conditionally compiled.

# Research: sources/linux/rust/macros/vtable.rs

## Purpose
This file implements `#[vtable]`, a macro that lets Rust traits model Linux C vtables with optional function pointers. It generates associated constants that tell C vtable construction code whether an implementation supplied each optional method.

## Important APIs/Data Structures
`handle_trait` transforms a `syn::ItemTrait`. `handle_impl` transforms a `syn::ItemImpl`. The public helper `vtable(input: Item) -> Result<TokenStream>` dispatches between trait and impl items.

## Control Flow
For a trait, the macro appends `USE_VTABLE_ATTR` as a marker and generates `HAS_METHOD: bool = false` for every trait method, preserving method `#[cfg]` attributes. For an impl block, it records user-defined constants, appends `USE_VTABLE_ATTR`, and generates `HAS_METHOD: bool = true` for each implemented method unless the user already provided that constant. Non-trait and non-impl inputs produce a diagnostic.

## Dependencies
The module depends on `syn` for item representation, `quote::ToTokens`, `proc_macro2::Ident`, `HashSet` for override detection, and `helpers::gather_cfg_attrs` for cfg propagation.

## Integration Points
Traits annotated with `#[vtable]` can be used by kernel Rust abstractions that build C-side tables with nullable callbacks. The generated marker constant prevents implementers from forgetting the attribute on impl blocks.

## Risks
Only method presence is tracked; required-vs-optional semantics still depend on trait defaults and downstream vtable generation. Method names are uppercased mechanically for `HAS_*`; unusual names or cfg combinations need care. User overrides of generated constants are allowed and can lie if misused.

## Test/Build Signals
The public docs include assertions for `HAS_FOO` and `HAS_BAR`. Additional compile tests should cover cfg-gated methods, explicit `HAS_*` overrides, and rejecting non-trait/non-impl targets.

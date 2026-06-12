# Research: sources/linux/rust/pin-init/internal/src/init.rs

## Purpose
This file implements the parser and expander for the `init!` and `pin_init!` macros. It turns struct-initializer-like syntax into safe initializer closures that handle field order, partial initialization, pin projections, and cleanup on failure.

## Important APIs/Data Structures
`Initializer` represents the whole macro input, including optional attributes, optional `&this in`, target path, fields, zeroing rest syntax, and error type. `InitializerField` contains attributes and an `InitializerKind`: value initialization, in-place `<-` initialization, or arbitrary code block. `InitKind` tracks normal vs zeroing initialization.

## Control Flow
`expand` determines the error type, selects pin or non-pin data traits, validates `..Zeroable::init_zeroed()`, optionally creates a `NonNull<Self>` named by `&this in`, generates field initialization code, emits field-completeness/alignment checks, wraps everything in a closure produced by `PinData::make_closure` or `InitData::make_closure`, and returns `pin_init_from_closure` or `init_from_closure`. `init_fields` writes value fields, delegates `<-` fields to `Init` or `PinInit`, creates `DropGuard`s for initialized fields, exposes temporary field bindings, and forgets guards after all fields succeed.

## Dependencies
It depends on `syn` parsing, `quote`, `proc_macro2::Span`, `DiagCtxt`, and runtime internals such as `InitOk`, `DropGuard`, `HasPinData`, `HasInitData`, `PinData`, and `InitData`.

## Integration Points
The macros exported by `pin-init/internal/src/lib.rs` feed this expander. It relies on `#[pin_data]` output for pinned fields and on public `pin-init/src/lib.rs` traits for initializer semantics.

## Risks
This is a core safety boundary. Generated code must not create references to uninitialized fields, must drop only initialized fields on failure, must enforce alignment, and must require `PinInit` for structurally pinned fields. The zeroing pattern is intentionally narrow. Arbitrary code blocks can run between field initializations, so guard ordering is critical.

## Test/Build Signals
Compile-fail tests should cover missing fields, duplicate fields, unaligned fields, bad rest syntax, wrong initializer kind for pinned fields, and invalid error annotations. Runtime tests should cover partial initialization failure cleanup.

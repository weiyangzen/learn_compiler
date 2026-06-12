# Research: sources/linux/rust/pin-init/internal/src/zeroable.rs

## Purpose
This file implements derive macros for the `Zeroable` marker trait. It supports a strict derive that errors when fields are not zeroable and a maybe derive that silently omits the impl unless bounds can be satisfied.

## Important APIs/Data Structures
`derive(input, dcx)` backs `#[derive(Zeroable)]`. `maybe_derive(input, dcx)` backs `#[derive(MaybeZeroable)]`. Both accept structs and unions and reject enums.

## Control Flow
Both functions extract fields from structs or unions. The strict derive adds `Zeroable` bounds to type parameters, emits an unsafe impl, and emits a const helper that calls `assert_zeroable` for every concrete field type. The maybe derive adds type parameter bounds plus explicit where predicates requiring each field type to implement `Zeroable` under an HRTB, then emits the unsafe impl. If those predicates fail, the impl is not usable.

## Dependencies
It depends on `syn` derive input structures, `quote`, and `DiagCtxt`. Generated code depends on `::pin_init::Zeroable`.

## Integration Points
The derives are re-exported by `pin-init/src/lib.rs` and are used with `init_zeroed` and `..Zeroable::init_zeroed()` support in `init!`/`pin_init!`.

## Risks
Enums are rejected because all-zero discriminants are not generally valid. The unsafe impl assumes zeroed padding is acceptable and every field is zeroable. The maybe derive's "silent" behavior depends on trait resolution, so users may not immediately notice absence of an impl until using a zeroing API.

## Test/Build Signals
Tests should include structs, unions, generics, non-zeroable fields, and enum rejection. Runtime smoke tests can verify `zeroed::<T>()` produces expected field values for derived structs.

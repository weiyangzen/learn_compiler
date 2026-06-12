# Research: sources/gcc/libgrust/rustc-lib/core/src/pin.rs

## Purpose
`pin.rs` defines `core::pin::Pin<P>`, the standard library abstraction for values whose pointee must not move after pinning. The file is both executable API code and the canonical semantics document for pinning, drop guarantees, and structural pinning choices used across futures, self-referential types, and intrusive data structures.

## Important APIs/data structures
- `#[lang = "pin"] pub struct Pin<P> { pointer: P }` is a transparent wrapper around a pointer-like type.
- Safe constructors for `Unpin` targets:
  - `Pin::new`
  - `Pin::into_inner`
- Unsafe general constructors/escape hatches:
  - `Pin::new_unchecked`
  - `Pin::into_inner_unchecked`
  - `Pin::get_unchecked_mut`
  - `Pin::map_unchecked`
  - `Pin::map_unchecked_mut`
- Access/reborrow APIs:
  - `as_ref`
  - `as_mut`
  - `into_ref`
  - `get_ref`
  - `get_mut` for `T: Unpin`
  - `set`
- Static helpers:
  - unstable `Pin::static_ref`
  - unstable `Pin::static_mut`
- Trait implementations cover comparison, ordering, hashing, formatting, `Deref`, `DerefMut` for `Unpin` targets, `Receiver`, `CoerceUnsized`, and `DispatchFromDyn`.

## Control flow
- Safe APIs distinguish sharply between `P::Target: Unpin` and potentially pinned targets; the former can unwrap or expose `&mut T`, while the latter require preserving the wrapper.
- Reborrow methods (`as_ref`, `as_mut`) are thin wrappers over `new_unchecked` and rely on the original pin contract staying intact.
- Projection helpers (`map_unchecked*`) explicitly shift responsibility to the caller to guarantee the projected field stays pinned whenever the parent stays pinned.
- `set` is allowed because overwriting runs the old value’s destructor first, preserving the drop guarantee even though the storage contents change.
- Trait impls are handwritten instead of derived to avoid exposing `&self.pointer` to untrusted trait code in ways that could violate pinning assumptions.

## Dependencies
- Uses `crate::marker::Unpin` as the core “pinning has no effect” gate.
- Uses pointer traits from `crate::ops::{Deref, DerefMut, CoerceUnsized, DispatchFromDyn, Receiver}`.
- Uses comparison, hashing, and formatting traits from `crate::cmp`, `crate::hash`, and `crate::fmt`.
- Relies on compiler-facing attributes like `#[lang = "pin"]`, `#[fundamental]`, const-stability tags, and unstable feature gates.

## Integration points
- `Option::as_pin_ref` and `Option::as_pin_mut` in `option.rs` project through `Pin`.
- The module documentation explicitly frames `Pin` as foundational for `Future::poll`, intrusive lists, and self-referential structs.
- `DerefMut` is only implemented for `Pin<P>` when `P::Target: Unpin`, making `Pin` behavior integrate with the rest of the language’s mutability rules.
- Coercion traits allow pinned smart pointers to participate in unsizing and dynamic dispatch when the underlying pointer type supports it.

## Risks
- Almost all interesting power in this file sits behind unsafe APIs whose contracts are semantic, not mechanically checked. Violating them creates soundness bugs in otherwise safe downstream code.
- Structural pinning is a design discipline, not a compiler-enforced property. Incorrect projections, `Drop` implementations, or `Unpin` impls can invalidate the entire abstraction.
- The long module docs warn specifically against `#[repr(packed)]` types and projection patterns that could reintroduce `&mut T` access to pinned fields.
- `Pin` depends on `Deref`/`DerefMut` implementations not moving out of `self`; malicious or incorrect pointer types can break assumptions.

## Test/build signals
- The file is rich in explanatory rustdoc, including compile-fail examples and long-form unsafe-design guidance.
- Many APIs carry stability and const-stability attributes, showing this file is part of a widely consumed public contract.
- There are no inline unit tests here; the strongest signals are documentation examples and the breadth of downstream standard-library dependence on `Pin`.

# Research: sources/gcc/libgrust/rustc-lib/core/src/option.rs

## Purpose
`option.rs` defines `core::option::Option<T>`, the standard sum type for optional values. In `libcore`, it is both a language-facing primitive (`#[lang = "Some"]`, `#[lang = "None"]`) and a heavily optimized utility type used for nullable-pointer optimization, control-flow composition, iterator adaptation, and `?`-style early return on optional computations.

## Important APIs/data structures
- `pub enum Option<T> { None, Some(T) }` is the central data structure and carries `#[rustc_diagnostic_item = "option_type"]`.
- Query/reference adapters: `is_some`, `is_none`, `contains`, `as_ref`, `as_mut`, `as_pin_ref`, `as_pin_mut`.
- Extraction/default APIs: `expect`, `unwrap`, `unwrap_or`, `unwrap_or_else`, `unwrap_or_default`.
- Transform/combinator APIs: `map`, `map_or`, `map_or_else`, `ok_or`, `ok_or_else`, `and`, `and_then`, `filter`, `or`, `or_else`, `xor`, `zip`, `zip_with`, `transpose`, `flatten`.
- Mutation/entry APIs: `insert`, `get_or_insert`, `get_or_insert_with`, `take`, `replace`.
- Iterator machinery: private `Item<A>` plus public `Iter<'a, A>`, `IterMut<'a, A>`, and `IntoIter<A>`.
- Error/control-flow type: `NoneError`, used by the unstable `ops::Try for Option<T>` implementation.

## Control flow
- Nearly every method is implemented as a direct `match` on `self`, keeping the `Some` fast path trivial and `None` propagation explicit.
- Panic-producing methods split cold paths into `expect_failed` and `expect_none_failed` so the hot methods stay small and inline-friendly.
- Entry-like methods mutate in place, then use an exhaustive `match`; impossible `None` branches are closed with `hint::unreachable_unchecked()`.
- `zip_with` uses the unstable `?`/`Try` integration to short-circuit on `None`.
- `FromIterator<Option<A>> for Option<V>` converts each item to `Result<_, ()>`, collects, and turns the result back into `Option`, which causes collection to stop at the first `None`.
- `flatten` delegates to `and_then(convert::identity)`, so nested options collapse through the same combinator path as general monadic chaining.

## Dependencies
- Uses `crate::iter::{FromIterator, FusedIterator, TrustedLen}` for iterator traits and collect integration.
- Uses `crate::pin::Pin` for pinned adapters over `Option<T>`.
- Uses `crate::{convert, fmt, hint, mem}` and `crate::ops::{self, Deref, DerefMut}` for identity transforms, formatting, unreachable hints, in-place replacement, `Try`, and deref-based helpers.
- Stability and const behavior are controlled through many `#[stable]`, `#[unstable]`, `#[rustc_const_*]`, and lang-item attributes.

## Integration points
- Imported into the core prelude through `prelude/v1.rs`, including `Option`, `Some`, and `None`.
- Serves as the optional counterpart for pointer/niche optimizations documented in the module header and relied on throughout `core`.
- Interacts with `Pin` via `as_pin_ref` and `as_pin_mut`, allowing pinned optional fields to be projected without moving them.
- Integrates with `Result` via `ok_or`, `ok_or_else`, and `transpose`.
- Integrates with compiler control flow through `ops::Try` and the `NoneError` diagnostic item.

## Risks
- Soundness depends on methods that use `unsafe` remaining aligned with their invariants, especially `as_pin_mut`, `insert`, and `get_or_insert_with`.
- `unwrap`/`expect` and the unstable `unwrap_none`/`expect_none` variants are panic boundaries; misuse changes program behavior rather than type behavior.
- `Option`’s representation guarantees are intentionally narrow. Code outside the documented niche-optimized cases should not assume `Option<T>` layout equals `T`.
- The `Try` implementation and several convenience APIs are unstable, so downstream behavior may differ from stable Rust expectations.

## Test/build signals
- The file contains dense rustdoc examples, including `should_panic` cases for extraction APIs and examples for collection/iteration behavior.
- Trait, stability, const, and lang-item annotations indicate this file is part of the compiler and standard-library surface contract, not just an internal helper.
- There are no inline `#[test]` blocks here; the main verification signal is documentation coverage plus compiler integration via lang items and diagnostic items.

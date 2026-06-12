# Research: sources/gcc/libgrust/rustc-lib/core/src/lazy.rs

## Purpose

This file implements one-time initialization primitives for `core`: `OnceCell<T>` and `Lazy<T, F>`. It provides dependency-free lazy storage for environments where `std` synchronization primitives are unavailable or unnecessary.

## Important APIs/Data Structures

- `pub struct OnceCell<T>`
  - Storage: `inner: UnsafeCell<Option<T>>`
  - Key methods:
    - `const fn new()`
    - `get`, `get_mut`
    - `set`
    - `get_or_init`
    - `get_or_try_init`
    - `into_inner`
    - `take`
  - Trait impls: `Default`, `Debug`, `Clone`, `PartialEq`, `Eq`, `From<T>`
- `pub struct Lazy<T, F = fn() -> T>`
  - Storage:
    - `cell: OnceCell<T>`
    - `init: Cell<Option<F>>`
  - Key methods/traits:
    - `const fn new(init: F)`
    - `fn force(this: &Lazy<T, F>) -> &T`
    - `Deref<Target = T>`
    - `Default` when `T: Default`

## Control Flow

`OnceCell` uses `UnsafeCell<Option<T>>` to allow interior mutation while exposing only shared references after initialization. `get` and `get_mut` read the option through unsafe access justified by aliasing or uniqueness. `set` first checks whether the slot already holds `Some`, returning `Err(value)` if full; otherwise it writes `Some(value)` exactly once.

`get_or_init` is a thin infallible wrapper over `get_or_try_init`. `get_or_try_init` first returns immediately if a value is already present. If not, it runs the initializer closure, attempts `set`, asserts that this succeeds, and finally returns the stored reference. That assert is the reentrant-initialization guard.

`take` requires `&mut self`, replacing the whole cell with `Default` and then extracting the old inner option safely. `Lazy::force` delegates to the inner `OnceCell`, taking the initializer closure from `Cell<Option<F>>`; if the closure was already taken without successfully producing a value, it panics with a poisoned-state message.

## Dependencies

- `crate::cell::{Cell, UnsafeCell}`
- `crate::fmt`
- `crate::mem`
- `crate::ops::Deref`

## Integration Points

- Exported from `core/src/lib.rs` behind `pub mod lazy` and the `once_cell` unstable feature gate.
- `Lazy` composes directly on top of `OnceCell`, so `OnceCell` is the primitive and `Lazy` is the ergonomic wrapper.
- `Deref` integration makes `Lazy<T, F>` usable in APIs expecting `&T` once forced.

## Risks

- This is explicitly non-synchronized; concurrent access is out of scope and would be unsound without external synchronization.
- The file notes that some forms of reentrant initialization may lead to UB; the current `assert!(self.set(val).is_ok(), "reentrant init")` is a defensive runtime guard, not a full concurrency primitive.
- `UnsafeCell` means correctness relies entirely on the “written at most once” invariant being preserved across all methods.
- `Lazy` poisoning is coarse: losing the initializer closure before producing a value turns future force attempts into panics.

## Test/Build Signals

- The file is feature-gated as unstable (`once_cell`), indicating active evolution.
- The inline docs include examples for initialization success, fallible initialization, and consumption APIs.
- Comments call out soundness concerns around reentrancy, which is an important maintenance and review signal.


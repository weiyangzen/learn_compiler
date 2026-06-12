# Research: sources/gcc/libgrust/rustc-lib/core/tests/lazy.rs

## Purpose
This file tests `core::lazy::{OnceCell, Lazy}` semantics, especially one-time initialization, mutation access, drop behavior, cloning, conversion traits, reentrant initialization failure, and lifetime interactions.

## Important APIs and Data Structures
The core APIs are `OnceCell::new`, `get`, `get_or_init`, `get_mut`, `set`, `clone`, `into_inner`, and `Lazy::new`. The tests also use `Cell`, `AtomicUsize`, and a local `Dropper` type to detect side effects and destructor timing.

## Control Flow
The first half checks standard state transitions: empty cell, initialization, ignored second initializer, mutable access after `set`, cloning, `From`/`PartialEq`, and extraction via `into_inner`. `lazy_new` verifies the closure runs exactly once under repeated dereference. `once_cell_drop` counts destructor execution, while `aliasing_in_get` exercises an aliasing pattern that previously mattered for borrow-checking and interior mutation rules. `reentrant_init` expects a panic on recursive initialization, and `dropck` intentionally stores a short-lived reference to exercise drop-check constraints at compile time.

## Dependencies
The file imports `core::cell::Cell`, `core::lazy::{Lazy, OnceCell}`, and `core::sync::atomic::{AtomicUsize, Ordering::SeqCst}`. It relies on the `once_cell` feature gate enabled in the root test crate.

## Integration Points
`lib.rs` registers this file as `mod lazy;`. The tests are self-contained and do not share helpers with other listed modules.

## Risks
Several tests intentionally probe tricky behavior rather than ordinary use cases. `reentrant_init` models a dangling-reference scenario and expects a panic; if reentrancy handling changes, the failure mode may shift. `dropck` is mostly a compile-time signal, so runtime output alone does not capture its value.

## Test/Build Signals
Signals are plain `#[test]` assertions plus one `#[should_panic(expected = "reentrant init")]`. Build success depends on unstable lazy-cell support being enabled by the crate root.

# Research: sources/linux/rust/syn/thread.rs

## Purpose
This file defines `ThreadBound<T>`, a wrapper that permits a value to be shared or copied across thread boundaries while only exposing references on the originating thread.

## Important APIs/data structures
- `ThreadBound<T>` stores `value: T` and the creating `ThreadId`.
- `ThreadBound::new` records the current thread.
- `ThreadBound::get` returns `Some(&T)` only on the original thread.
- Unsafe impls provide `Sync` for all `T` and `Send` for `T: Copy`.

## Control flow
Access checks compare `thread::current().id()` to the stored `thread_id`. `Debug` prints the wrapped value on the original thread and `"unknown"` elsewhere. `Copy` and `Clone` for `T: Copy` copy bytes even when called on a different thread.

## Dependencies
It depends on `std::thread::{self, ThreadId}` and formatting traits.

## Integration points
This is an internal safety utility for types that need global or cross-thread placement while guarding access to non-thread-safe values.

## Risks
The unsafe `Sync`/`Send` implementations rely on the claim that `T: Copy` cannot contain interior mutability or `Drop`. Comments flag that this assumption would need revisiting if Rust's Copy/Drop or UnsafeCell rules change.

## Test/build signals
Tests should validate same-thread access, cross-thread denial, debug formatting, and trait bounds. Build success alone does not prove the unsafe invariants.

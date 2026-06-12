# Research: sources/linux/rust/kernel/types.rs

## Purpose
This file contains core utility types used across Rust kernel abstractions: foreign ownership transfer, scope cleanup, opaque FFI storage, and a marker for non-thread-safe values.

## Important APIs/data structures
`ForeignOwnable` is an unsafe trait for transferring Rust-owned values to and from foreign code through `*mut c_void`, with borrow and mutable-borrow associated types. `ScopeGuard<T, F>` runs cleanup on drop unless dismissed. `Opaque<T>` wraps C-owned or C-visible state in `UnsafeCell<MaybeUninit<T>>` and is pinned. `NotThreadSafe` is a `PhantomData<*mut ()>` marker.

## Control flow
`ForeignOwnable` implementations convert to raw foreign pointers and later reconstruct or borrow them under unsafe contracts. `ScopeGuard` stores `Some((data, cleanup))`, returns data from `dismiss`, and calls cleanup in `Drop` if still armed. `Opaque` constructors create initialized, uninitialized, or zeroed storage; `ffi_init` and `try_ffi_init` pass a raw pointer to initialization closures; `get` and cast helpers expose raw access.

## Dependencies
The file depends on core cell, memory, pinning, deref traits, `c_void`, and pin-init traits `PinInit`, `Wrapper`, and `Zeroable`.

## Integration points
Most FFI wrappers in this group use `Opaque` for embedded C structs such as locks, wait queues, timers, tasks, USB devices, and workqueues. `ScopeGuard` is used by `Guard::do_unlocked` to ensure relocking. `NotThreadSafe` appears in current-task, RCU, and lock guard types.

## Risks
`ForeignOwnable` pointer provenance and aliasing contracts are entirely unsafe-trait obligations. `Opaque` permits uninitialized and externally mutated data, so every raw access must re-establish the C-side validity requirements. `ScopeGuard::dismiss` consumes the guard; misuse through unsafe code could violate its internal `Option` invariant.

## Test/build signals
Examples cover scope guard cleanup patterns and opaque C field access. Build signals include successful pin-init integration for opaque wrapper initialization and `Zeroable` use in generated initializers.

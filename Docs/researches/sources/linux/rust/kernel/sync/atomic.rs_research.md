# Research: sources/linux/rust/kernel/sync/atomic.rs

## Purpose

This file provides Linux Kernel Memory Model compatible atomic primitives for Rust kernel code. It intentionally maps to kernel C atomic helpers rather than Rust's standard atomics.

## Important APIs and Data Structures

`Atomic<T>` wraps `AtomicRepr<T::Repr>`. Unsafe trait `AtomicType` defines the representation type, and unsafe trait `AtomicAdd` defines arithmetic deltas. Public ordering marker types are re-exported from `ordering`. `AtomicFlag` provides an architecture-conscious boolean flag optimized for read-modify-write operations.

## Control Flow

`Atomic::new` transmutes values into their representation under the `AtomicType` contract. `from_ptr` casts existing storage to an atomic reference when the caller proves LKMM-safe access. `load`, `store`, `xchg`, `cmpxchg`, `fetch_add`, and `fetch_sub` dispatch on the ordering marker's `OrderingType` to the appropriate `AtomicBasicOps`, `AtomicExchangeOps`, or `AtomicArithmeticOps` method. Raw-pointer helper functions are thin `from_ptr` shortcuts.

## Dependencies

The module depends on sibling `internal`, `ordering`, and `predefine` modules, `build_error!` for impossible ordering combinations, and kernel C atomic bindings through `AtomicRepr` operation traits.

## Integration Points

Rust code can interact with C fields updated by `READ_ONCE`, `WRITE_ONCE`, `smp_load_acquire`, `smp_store_release`, `atomic_t`, and `atomic64_t`. `Atomic::as_ptr` and raw helper functions are intended for C/Rust shared data structures.

## Risks

`AtomicType` implementers must prove size, alignment, bit validity, and round-trip transmutability. `from_ptr` and raw helpers are unsafe because mixed non-atomic concurrent access can still race under LKMM. Unsupported orderings are rejected at compile time through trait bounds or `build_error!`.

## Test and Build Signals

The sibling predefined-type module contains `rust_atomics` KUnit tests covering load/store, acquire/release, exchange, compare-exchange, arithmetic, bool, pointers, and `AtomicFlag`. Build validation also depends on architecture support for configured atomic representations.

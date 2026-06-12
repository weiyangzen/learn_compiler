# Research: sources/linux/rust/kernel/sync/atomic/internal.rs

## Purpose

This file implements the internal bridge from Rust atomic operation traits to concrete Linux C atomic helper functions.

## Important APIs and Data Structures

`AtomicImpl` is a sealed trait for representation types supported by the C or low-level atomic helpers: `i8`, `i16`, `*const c_void`, `i32`, and `i64`. `AtomicRepr<T>` is a transparent `UnsafeCell<T>`. The generated operation traits are `AtomicBasicOps`, `AtomicExchangeOps`, and `AtomicArithmeticOps`.

## Control Flow

Macro families declare trait methods and implement them for each representation-to-C-prefix mapping. Basic operations generate read and set variants, exchange operations generate xchg and try-cmpxchg variants for full/acquire/release/relaxed orderings, and arithmetic operations generate add/fetch-add/fetch-sub for `i32` and `i64`. Each generated method casts the `AtomicRepr` pointer to the C helper's expected pointer type.

## Dependencies

The module depends on generated `bindings`, `crate::macros::paste`, `UnsafeCell`, `ffi::c_void`, and a `static_assert!` requiring `CONFIG_ARCH_SUPPORTS_ATOMIC_RMW` for byte, halfword, and pointer atomic behavior.

## Integration Points

This is consumed by `atomic.rs`; public users normally interact through `Atomic<T>`. The representation mapping lets predefined Rust types reuse existing `atomic_t`, `atomic64_t`, and lower-level pointer/byte helpers.

## Risks

The macro-generated methods rely on exact binding names and signatures. Architectures without native atomic read-modify-write support are blocked by static assertion because current small/pointer load-store helpers rely on those guarantees. Arithmetic is intentionally limited to full-width integer atomic types.

## Test and Build Signals

Validation comes from compiling generated methods for all mapped types and from the KUnit tests in `predefine.rs` that exercise public operations backed by these traits.

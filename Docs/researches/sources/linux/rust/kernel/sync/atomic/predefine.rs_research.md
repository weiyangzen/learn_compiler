# Research: sources/linux/rust/kernel/sync/atomic/predefine.rs

## Purpose

This file defines the built-in Rust types supported by the kernel `Atomic<T>` wrapper and supplies KUnit coverage for those atomics.

## Important APIs and Data Structures

It implements `AtomicType` for `bool`, integer primitives, pointer types, `isize`, and `usize`. It implements `AtomicAdd` for arithmetic-capable integer types. The internal `isize_atomic_repr` type maps pointer-width integers to `i32` or `i64` depending on configuration.

## Control Flow

Compile-time `static_assert!` checks size and alignment compatibility for `bool`, `isize`, and `usize`. Pointer types use `*const c_void` as representation. Unsigned integers map to signed representations of equal width, relying on round-trip transmutability. The KUnit test module exercises public atomic operations over all supported primitive categories.

## Dependencies

The module depends on `static_assert!`, core `size_of`/`align_of`, `ffi::c_void`, configuration flags such as `CONFIG_64BIT` and `testlib`, and `crate::macros::kunit_tests`.

## Integration Points

By implementing these traits, the file makes `Atomic<bool>`, `Atomic<i32>`, `Atomic<u64>`, atomic pointers, and similar forms available to general Rust kernel code. It also backs the public raw helper functions in `atomic.rs`.

## Risks

The safety of each implementation rests on representation compatibility and valid bit patterns. Pointer atomics transfer pointer values but do not make dereferencing safe. Arithmetic wraps through the signed representation, so only types with explicitly provided `AtomicAdd` support can use arithmetic APIs.

## Test and Build Signals

The `rust_atomics` KUnit tests cover basic, acquire/release, exchange, compare-exchange, arithmetic, bool, pointer, and `AtomicFlag` behavior. Static assertions provide immediate build failures on incompatible layout assumptions.

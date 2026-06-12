# Research: sources/linux/rust/pin-init/src/alloc.rs

## Purpose
This file adds heap-backed in-place initialization support for `Box` and `Arc` when `alloc` or `std` support is available.

## Important APIs/Data Structures
`InPlaceInit<T>` defines `try_pin_init`, `pin_init`, `try_init`, and `init` for smart pointers. `InPlaceWrite<T>` implementations for `Box<MaybeUninit<T>>` convert uninitialized boxed memory into initialized `Box<T>` or `Pin<Box<T>>`. The file also implements `ZeroableOption` for `Box<T>`.

## Control Flow
`Box<T>` allocation uses `try_new_uninit!` and delegates to `write_pin_init` or `write_init`. `Arc<T>` allocation creates an uninitialized `Arc`, obtains a unique mutable slot with `Arc::get_mut`, runs the initializer, and calls `assume_init`, using `Pin::new_unchecked` for pinned initialization. Convenience methods adapt infallible initializer errors into allocation errors.

## Dependencies
It depends on `alloc` or `std` smart pointers, `core::alloc::AllocError` when available, `MaybeUninit`, `Pin`, and public pin-init traits and closure constructors.

## Integration Points
Public docs and examples call `Box::pin_init`, `Box::init`, `Arc::pin_init`, and `Arc::try_pin_init`. This file is re-exported as `pin_init::InPlaceInit` from `src/lib.rs`.

## Risks
Soundness depends on uninitialized allocations not dropping `T` on initializer failure, unique access to newly created `Arc`, and pinned objects not moving after being pinned. Feature gating differs between `alloc` and `std`, especially around `try_new_uninit` vs `new_uninit`.

## Test/Build Signals
Examples using `Box::init`, `Box::pin_init`, and `Arc::pin_init` exercise this file. Build signals include successful compilation under `alloc` and under `std` without `alloc`.

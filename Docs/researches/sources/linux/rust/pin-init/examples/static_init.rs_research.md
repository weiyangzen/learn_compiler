# Research: sources/linux/rust/pin-init/examples/static_init.rs

## Purpose
This example demonstrates lazy initialization of a pinned static value using `PinInit`. It models a static object whose backing storage is `MaybeUninit<T>` and whose initializer is consumed on first dereference.

## Important APIs/Data Structures
`StaticInit<T, I>` stores `UnsafeCell<MaybeUninit<T>>`, `Cell<Option<I>>`, a `SpinLock`, and `present: Cell<bool>`. `CountInit` implements `PinInit<CMutex<usize>>`. `COUNT` is a static `StaticInit<CMutex<usize>, CountInit>`.

## Control Flow
`Deref` first returns the initialized reference if `present` is true. Otherwise it acquires the spinlock, rechecks presence, takes the initializer, runs `__pinned_init` into the static cell, sets `present`, and returns an initialized reference. `main` concurrently increments both a local `Arc<CMutex<usize>>` and the static `COUNT`.

## Dependencies
It depends on the local `mutex` example, `pin_init::*`, `UnsafeCell`, `MaybeUninit`, `Cell`, threads, `Arc`, and sleeping under `std`.

## Integration Points
The example shows how `PinInit` can initialize global storage exactly once while keeping the resulting value at a stable address. It uses the example `CMutex` as the initialized payload.

## Risks
`Sync` and `Send` are manually implemented and rely on the custom spinlock and `present` checks. The code uses `Cell` in a static context, so correctness depends on external synchronization. `Deref` calls `std::thread::sleep` unconditionally inside the slow path, so it is example-only and `std`-oriented.

## Test/Build Signals
Runtime success under `std` is final assertion on the local mutex count. Static count is printed and exercised by concurrent access.

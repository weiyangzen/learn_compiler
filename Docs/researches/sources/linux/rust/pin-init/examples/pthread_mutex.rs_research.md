# Research: sources/linux/rust/pin-init/examples/pthread_mutex.rs

## Purpose
This example wraps `libc::pthread_mutex_t` in a pinned Rust type, showing how pin-init can safely initialize and destroy C resources in place.

## Important APIs/Data Structures
`PThreadMutex<T>` contains pinned `raw: UnsafeCell<pthread_mutex_t>`, `data: UnsafeCell<T>`, and pinned `PhantomPinned`. `PThreadMutex::new` returns `impl PinInit<Self, Error>`. `PThreadMutexGuard` locks and unlocks the raw pthread mutex and derefs to `T`. The local `Error` enum maps I/O and allocation failures.

## Control Flow
`new` defines `init_raw`, which initializes pthread attributes, sets mutex type, writes `PTHREAD_MUTEX_INITIALIZER`, calls `pthread_mutex_init`, destroys attributes, and returns errors on failed libc calls. The outer `pin_init!` initializes data, raw mutex, and pin marker. `PinnedDrop` destroys the pthread mutex. The example test spawns workers sharing an `Arc<Pin<PThreadMutex<usize>>>` and checks the final count.

## Dependencies
The file depends on `libc`, `pin_init::*`, `UnsafeCell`, `MaybeUninit`, `Pin`, `Arc`, threads, and feature-gated allocation errors. The module is disabled on Windows.

## Integration Points
It demonstrates integration with C APIs whose objects must be initialized at their final address and explicitly destroyed.

## Risks
The raw mutex initialization path must clean up attributes on every failure. The code assumes `UnsafeCell<T>` layout compatibility for raw initialization. Runtime is heavy: 20 threads and 1,000,000 iterations each. The test is ignored under Miri.

## Test/Build Signals
`main` is a test outside Windows and is ignored for Miri. Success requires libc availability, thread execution, and final count equality.

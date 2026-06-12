# Research: sources/linux/rust/kernel/xarray.rs

## Purpose
This file provides a Rust ownership wrapper around the Linux XArray API for sparse integer-to-object storage. `XArray<T>` stores entries that came from `T::into_foreign`, guards access with the kernel XArray lock, and destroys all owned entries during pinned drop.

## Important APIs/Data Structures
`XArray<T: ForeignOwnable>` owns an `Opaque<bindings::xarray>` plus `PhantomData<T>`. `AllocKind` selects `XA_FLAGS_ALLOC` or `XA_FLAGS_ALLOC1`. `Guard<'a, T>` represents the held XArray lock and exposes `get`, `get_mut`, `remove`, and `store`. `StoreError<T>` preserves both the kernel `Error` and the value that failed to store.

## Control Flow
`XArray::new` builds a `PinInit<Self>` and initializes the C xarray with `xa_init_flags`. `lock` and `try_lock` acquire the C lock and return a non-send guard. Reads call `xa_load` and borrow through `ForeignOwnable`. `store` converts the value into a foreign pointer, calls `__xa_store`, converts `xa_err` into `Error` on failure, and restores ownership of the value when the store fails. Drop iterates present entries with `xa_find`/`xa_find_after`, reconstructs each `T`, drops it, then calls `xa_destroy`.

## Dependencies
The wrapper depends on kernel bindings for XArray operations, `ForeignOwnable` for pointer ownership, `pin_init` macros for pinned initialization and destruction, `alloc::Flags` for GFP flags, and `NotThreadSafe` to keep guards thread-local.

## Integration Points
It integrates with kernel Rust allocation containers such as `KBox` through `ForeignOwnable`, with C XArray storage through `bindings`, and with pin-init-generated `PinnedDrop`. It is intended for code that needs sparse keyed ownership while preserving kernel lock discipline.

## Risks
Safety depends on every stored pointer coming from `T::into_foreign`, on `T::FOREIGN_ALIGN >= 4`, and on callers not using borrowed entries after mutable guard operations. `__xa_store` may drop and reacquire the lock for allocation, so users must not assume uninterrupted critical-section semantics across allocation. The `Sync` impl is valid only because access is serialized and requires `T: Send`.

## Test/Build Signals
The doc example exercises store, replacement, mutation, and removal. Build signals include successful bindgen availability for `xarray` symbols, `pin_data(PinnedDrop)` expansion, and the compile-time alignment assertion in `store`.

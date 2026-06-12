# Research: sources/linux/rust/kernel/sync/arc.rs

## Purpose

This file implements the Rust kernel `Arc` family: reference-counted, pinned, heap-allocated ownership backed by the kernel `Refcount` type. It provides shared ownership without weak references and with kernel allocation flags.

## Important APIs and Data Structures

`Arc<T>` stores a non-null pointer to `ArcInner<T>`, which contains `Refcount` and data. `ArcBorrow<'a, T>` is a single-pointer borrowed form that can be upgraded by incrementing the refcount. `UniqueArc<T>` represents a refcounted allocation known to have count one, supporting mutation and delayed initialization through `MaybeUninit`.

## Control Flow

`Arc::new` allocates `ArcInner` in `KBox`, initializes refcount to one, leaks the box, and wraps the pointer. `clone` increments the refcount; `drop` decrements and frees the `KBox` when it reaches zero. `into_raw` and `from_raw` transfer ownership across raw pointers by recovering the container address from the data pointer. `into_unique_or_drop` decrements the count and returns a pinned `UniqueArc` only if no other references remain.

## Dependencies

The module depends on `KBox`, `Flags`, `AllocError`, `Refcount`, `ForeignOwnable`, `InPlaceInit`, `pin_init`, `Layout`, `NonNull`, `Pin`, `MaybeUninit`, and formatting/borrow traits. `std_vendor` adds `Any` downcasting support.

## Integration Points

`Arc` is the standard shared pointer for Rust kernel objects such as work items and synchronized data. `ForeignOwnable` lets C callbacks hold and return ownership through opaque pointers. `UniqueArc` integrates with pin initialization for lock-containing or otherwise pinned types.

## Risks

Raw pointer conversion must pair exactly one `from_raw` with each ownership-bearing `into_raw`. `ArcBorrow::from_raw` requires the refcount not reach zero and no `UniqueArc` mutable access for the borrow lifetime. `Arc` pins its contents, so APIs intentionally avoid `get_mut`.

## Test and Build Signals

The file contains extensive doctests for construction, cloning, method receivers, coercion, raw ownership, `UniqueArc`, and pinned initialization. Build signals include refcount API compatibility, allocator integration, and pin-init trait checking.

# Research: sources/linux/rust/kernel/sync/locked_by.rs

## Purpose
This file provides `LockedBy<T, U>`, a wrapper for data protected by a lock that lives elsewhere. It models cases where container-level locking protects fields in contained objects.

## Important APIs/data structures
`LockedBy<T, U>` stores an owner pointer and an `UnsafeCell<T>`. `new` records the address of the owner data inside a `Lock<U, B>`. `access` returns `&T` when passed the correct shared owner reference and `T: Sync`; `access_mut` returns `&mut T` when passed the correct mutable owner reference.

## Control flow
Construction records `owner.data.get()` from the lock and asserts the lock wrapper is not zero-sized. Access methods assert `U` is not zero-sized, compare the provided owner reference address with the stored owner pointer, panic on mismatch, and then project through `UnsafeCell`.

## Dependencies
The file depends on the generic `Lock` and `Backend`, `build_assert`, `UnsafeCell`, `size_of`, and pointer equality.

## Integration points
It composes with any lock backend because the owner is a `Lock<U, B>`. The global-lock layer provides `GlobalLockedBy`, a similar abstraction for statically unique global locks.

## Risks
The wrapper does runtime owner identity checking but does not itself acquire locks. Correctness depends on callers obtaining owner references from an active guard. Owner pointer reuse after free can make data accessible again through a new allocation at the same address; the file argues this is not memory unsafe but it is a semantic hazard.

## Test/build signals
The embedded example documents directory/file aggregate locking. Useful tests should cover matching and mismatched owner behavior, shared access requiring `T: Sync`, mutable access through a mutable guard, and ZST build assertions.

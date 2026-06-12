# Research: sources/linux/rust/kernel/sync.rs

## Purpose

This file is the top-level synchronization module for Rust kernel code. It declares submodules, re-exports primary synchronization types, and defines lockdep class-key support shared by lock constructors.

## Important APIs and Data Structures

Public re-exports include `Arc`, `ArcBorrow`, `UniqueArc`, `Completion`, `CondVar`, mutex/spinlock/global-lock types, `LockedBy`, `Refcount`, and `SetOnce`. `LockClassKey` wraps `bindings::lock_class_key`. Macros `static_lock_class!` and `optional_name!` create static lock classes and default lock names.

## Control Flow

Static lock classes use `LockClassKey::new_static` in static storage and return a pinned static reference. Dynamic keys use `new_dynamic`, which calls `lockdep_register_key` through `Opaque::ffi_init`; `PinnedDrop` later calls `lockdep_unregister_key`. `optional_name!` either returns a supplied literal as a `CStr` or synthesizes a file-and-line name.

## Dependencies

The module depends on the kernel prelude, `Opaque`, pin initialization, lockdep C bindings, and sibling synchronization modules including `arc`, `atomic`, `completion`, `condvar`, `lock`, `rcu`, and `refcount`.

## Integration Points

Lock implementations and users call `static_lock_class!()` when constructing Rust locks, giving lockdep stable class identities. The module also provides the canonical import path for synchronization primitives across the Rust kernel tree.

## Risks

Dynamic lock class keys must remain pinned while registered. Static keys rely on never running `Drop`, which is true for static storage but unsafe elsewhere. Incorrectly reusing class keys can reduce lockdep diagnostic precision.

## Test and Build Signals

Examples show dynamic and static lock-class use with `SpinLock` and `Arc`. Build validation depends on lockdep binding availability and successful re-export of sibling modules.

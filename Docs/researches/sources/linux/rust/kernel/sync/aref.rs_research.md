# Research: sources/linux/rust/kernel/sync/aref.rs

## Purpose

This file implements `ARef<T>`, an owned smart pointer for objects that already have an internal C-style reference count. It avoids wrapping such objects in an extra Rust `Arc`.

## Important APIs and Data Structures

`AlwaysRefCounted` is an unsafe trait requiring `inc_ref` and unsafe `dec_ref`. `ARef<T>` stores `NonNull<T>` and owns one reference-count increment. It implements `Clone`, `Deref`, `Drop`, `From<&T>`, equality comparisons, and `into_raw`/unsafe `from_raw`.

## Control Flow

Implementers provide the object-specific get/put behavior. `ARef::from_raw` takes over an existing increment. `From<&T>` and `Clone` call `inc_ref` before constructing a new `ARef`. `Drop` calls `T::dec_ref` on the stored pointer. `into_raw` suppresses `Drop` and transfers the owned increment back to the caller.

## Dependencies

The module depends only on core pointer and ownership primitives: `NonNull`, `PhantomData`, `ManuallyDrop`, and `Deref`.

## Integration Points

Wrappers around kernel C objects such as devices, files, credentials, or other refcounted structs can implement `AlwaysRefCounted` and then use `ARef<T>` in Rust APIs to express ownership of a get/put reference.

## Risks

The unsafe trait must only be implemented for objects that are always refcounted and whose increment keeps memory alive until a matching decrement. `from_raw` is unsafe because it assumes an owned increment already exists. After `dec_ref`, the object may be freed immediately.

## Test and Build Signals

The file includes a doctest-style example for raw conversion. Additional validation is mostly by implementer-specific tests in modules that implement `AlwaysRefCounted`.

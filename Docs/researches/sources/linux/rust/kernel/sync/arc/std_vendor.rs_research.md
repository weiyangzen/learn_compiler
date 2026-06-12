# Research: sources/linux/rust/kernel/sync/arc/std_vendor.rs

## Purpose

This file vendors the standard-library-style `Arc<dyn Any + Send + Sync>::downcast` API for the kernel `Arc` implementation.

## Important APIs and Data Structures

The only API is `Arc<dyn Any + Send + Sync>::downcast<T>`, returning `Result<Arc<T>, Self>`. It uses the private `ArcInner<T>` layout from the parent module to cast the allocation after type checking.

## Control Flow

`downcast` calls `(*self).is::<T>()`. If the dynamic type matches, it casts the stored `NonNull<ArcInner<dyn Any + Send + Sync>>` to `NonNull<ArcInner<T>>`, forgets the original `Arc` so the refcount is not decremented, and returns a typed `Arc` from the same refcount ownership. If the type does not match, it returns the original `Arc` unchanged.

## Dependencies

The module depends on `core::any::Any`, `crate::sync::Arc`, and `crate::sync::arc::ArcInner`.

## Integration Points

This supports type-erased shared ownership patterns where subsystem registries or callback storage keep `Arc<dyn Any + Send + Sync>` and later recover concrete types.

## Risks

The cast is sound only because `Any::is::<T>()` proves the data type and because `ArcInner<T>` stores `T` as its trailing field. Forgetting the original `Arc` is required to preserve the single refcount ownership; missing it would double-drop.

## Test and Build Signals

There are no local tests. Build validation comes from privacy-scoped access to `ArcInner`, unsizing layout assumptions inherited from `Arc`, and trait bounds requiring `T: Any + Send + Sync`.

# Research: sources/linux/rust/kernel/alloc/kvec/errors.rs

## Purpose

This file defines the small error types used by capacity-preserving `Vec` operations in `alloc/kvec.rs`. These errors distinguish logical failures such as a full vector or invalid index from true allocation failures.

## Important APIs/data structures

- `PushError<T>(pub T)` is returned by `Vec::push_within_capacity` and preserves the element that could not be inserted.
- `RemoveError` is returned by `Vec::remove` when the index is out of bounds.
- `InsertError<T>` has `IndexOutOfBounds(T)` and `OutOfCapacity(T)` variants, preserving the attempted element in both cases.
- All three types implement `fmt::Debug`.
- All three convert into kernel `Error` as `EINVAL`.

## Control flow

There is no runtime algorithm beyond formatting and conversions. Callers construct these errors in `kvec.rs` when precondition checks fail. The `From` implementations intentionally map them to `EINVAL` rather than `ENOMEM`, because the failure is that the operation refused to resize or the index was invalid, not necessarily that memory was exhausted.

## Dependencies

The file depends on `kernel::fmt` for formatting and `kernel::prelude::*` for `Error` and `EINVAL`. It is imported and re-exported by `alloc/kvec.rs`.

## Integration points

These types are the public error surface for non-allocating vector operations. They let callers recover ownership of values that were not inserted and allow generic kernel error propagation through `Error` conversion when detailed value recovery is not needed.

## Risks

The main semantic risk is losing the attempted value if callers immediately convert `PushError<T>` or `InsertError<T>` into `Error`. The `EINVAL` mapping is deliberate but coarse; callers that need to distinguish capacity from index errors must inspect `InsertError` before conversion.

## Test/build signals

The error types are exercised indirectly by `kvec.rs` doc examples, including matching `InsertError::OutOfCapacity` and `InsertError::IndexOutOfBounds`. There are no local tests in this file.

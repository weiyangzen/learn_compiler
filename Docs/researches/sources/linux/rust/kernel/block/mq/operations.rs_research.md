# Research: sources/linux/rust/kernel/block/mq/operations.rs

## Purpose

This file defines the Rust blk-mq driver `Operations` trait and builds the C `blk_mq_ops` vtable that dispatches kernel callbacks into Rust driver methods.

## Important APIs/data structures

- `Operations` has associated `QueueData: ForeignOwnable` and required callbacks `queue_rq`, `commit_rqs`, and `complete`.
- Optional `poll` is controlled by the `#[vtable]` macro through `T::HAS_POLL`.
- `OperationsVTable<T>` contains C ABI callbacks and a static `bindings::blk_mq_ops`.
- `ForeignBorrowed<'a, T>` aliases the borrowed form of `ForeignOwnable` queue data.

## Control flow

The queue callback receives C `blk_mq_queue_data`, obtains the Rust `Request<T>`, sets its private refcount to 2, creates an `ARef<Request<T>>`, borrows queue data from `hctx.queue.queuedata`, starts the request, and calls `T::queue_rq`. Errors are converted to `blk_status_t`. Commit and poll callbacks borrow queue data or call trait methods directly. Complete callback recovers an `ARef` leaked by `Request::complete` and calls `T::complete`.

Request init initializes the private `RequestDataWrapper` refcount in the per-request PDU area. Request exit drops that wrapper. Hardware context init/exit are stubbed as successful/no-op.

## Dependencies

The file depends on `bindings`, `Request`, `RequestDataWrapper`, error conversion, `ARef`, `Refcount`, `ForeignOwnable`, `PhantomData`, `build_error!`, and `#[macros::vtable]`.

## Integration points

`TagSet::new` installs `OperationsVTable::<T>::build()` into `blk_mq_tag_set.ops`. `GenDiskBuilder` stores queue data later borrowed here. The request refcounting protocol is shared with `request.rs` and is central to sound request lifetime handling.

## Risks

The callback safety requirements are strict: C must provide live `hctx`, `bd`, and request pointers and must not touch a driver-owned request until it is ended. `queue_rq_callback` sets a raw refcount to 2, so any mismatch with `Request::end_ok`, `complete`, or tag lookup semantics can create leaks or use-after-free. Queue data comments mention older constructor names in places, so documentation should be kept synchronized with `GenDiskBuilder::build`.

## Test/build signals

There are no local tests. Build-time checks come from trait vtable generation, optional callback flags, C function pointer type compatibility, and the blk-mq example in `mq.rs`.

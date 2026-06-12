# Research: sources/linux/rust/kernel/block/mq/request.rs

## Purpose

This file wraps C `struct request` for Rust blk-mq drivers and implements the Rust-side reference counting protocol needed while requests are owned by a driver.

## Important APIs/data structures

- `Request<T>` is a transparent wrapper over `bindings::request` plus an operation type marker.
- `RequestDataWrapper` lives in the blk-mq private data area and contains a `Refcount`.
- `Request::aref_from_raw` converts a raw request pointer plus owned refcount into `ARef<Request<T>>`.
- `Request::start_unchecked` calls `blk_mq_start_request`.
- `Request::end_ok` atomically transitions refcount from 2 to 0 and calls `blk_mq_end_request`.
- `Request::complete` schedules completion through `blk_mq_complete_request_remote` or calls `T::complete` locally.
- `wrapper_ptr` and `wrapper_ref` locate the private `RequestDataWrapper`.

## Control flow

The request lifecycle has four tracked states: C-owned with refcount 0, driver-owned with no `ARef` at 1, driver-owned with one `ARef` at 2, and driver-owned with multiple `ARef`s above 2. Queueing sets the count to 2 in `operations.rs`. Ending succeeds only if the caller's `ARef` is the sole Rust reference, using an atomic compare-exchange from 2 to 0; then ownership returns to C. `complete` temporarily converts an `ARef` to raw, lets C schedule or run completion, and recovers the reference for local completion if needed.

## Dependencies

The file depends on `bindings`, `Operations`, `Result`, `ARef`, `AlwaysRefCounted`, `Refcount`, `Relaxed` atomics, `Opaque`, `NonNull`, and `PhantomData`.

## Integration points

`OperationsVTable` initializes and drops `RequestDataWrapper`, starts requests, and dispatches completions. Drivers receive `ARef<Request<T>>` values in `Operations::queue_rq` and must eventually call `end_ok` or `complete`/`complete` callback paths. Tag-set code can use refcount state to decide whether a tag maps to a live driver-owned request.

## Risks

The refcount protocol is intentionally different from ordinary object refcounting: zero is a valid C-owned state and reaching zero through normal `ARef` drop is a debug panic under `CONFIG_DEBUG_MISC`. `end_ok` fails if additional `ARef`s exist, so drivers must release clones before ending. `complete` must recover exactly the reference it leaked through `ARef::into_raw`. All wrapper pointer math relies on blk-mq allocating enough PDU space for `RequestDataWrapper`.

## Test/build signals

No local tests are defined. Build-time signals include `AlwaysRefCounted` trait compatibility and C binding function signatures. Runtime coverage would need blk-mq driver scenarios exercising queue, completion, remote completion, and failed `end_ok` due to extra references.

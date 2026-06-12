# Research: sources/gcc/libgfortran/io/async.h

## Purpose
Defines the asynchronous I/O feature switch, debug/synchronization macros, request types, and `async_unit` data structures used by libgfortran I/O code.

## Important APIs and Data Structures
- `ASYNC_IO`: compile-time feature flag derived from gthread capability macros.
- Lock/condition macros such as `LOCK`, `UNLOCK`, `LOCK_UNIT`, `WAIT_SIGNAL_MUTEX`, `SIGNAL`, and their debug-enabled variants.
- `enum aio_do`: request kinds processed by the async worker.
- `transfer_args`: union describing scalar or array transfer payloads.
- `struct adv_cond`: condition variable wrapper with a pending flag.
- `async_unit`: per-unit async state including locks, queue bookkeeping, IDs, current PDT, thread handle, and deferred error information.
- Public prototypes for initialization, waiting, queueing, and close helpers.

## Control Flow
This header does not execute logic directly beyond macros, but it defines the synchronization protocol the worker and callers follow. Under debug mode it wraps lock operations with tracking output and lock-owner bookkeeping; under normal mode it collapses to direct gthread calls or no-op ownership markers when threading is inactive. The condition-variable macros combine predicate checks, pending-bit management, and unlock/relock behavior in a specific pattern expected by `async.c`.

## Dependencies
- gthread types and feature macros from the broader build environment.
- I/O types such as `gfc_unit`, `st_parameter_dt`, and array descriptors from `io.h`/`libgfortran.h`.

## Integration Points
Included across the I/O subsystem, not just by `async.c`. Synchronous operations like `CLOSE`, `BACKSPACE`, `REWIND`, and `FLUSH` use these definitions to coordinate with pending async activity.

## Risks
- The heavy macro layer makes control flow harder to audit and debug.
- Debug and non-debug locking paths are not identical in detail, so races may hide in one mode and not the other.
- `WAIT_SIGNAL_MUTEX` encodes an unusual convention where it unlocks the mutex before returning, so misuse is easy if call sites assume a standard condition-wait pattern.

## Test/Build Signals
Key signals are correct feature gating on thread-capable vs. thread-incapable builds, absence of deadlocks under stress, and consistency between debug and release behavior. Header changes here can break many translation units even without touching implementation files.

# Research: sources/gcc/libgrust/rustc-lib/core/tests/atomic.rs

## Purpose
This file verifies basic atomic boolean and integer operations in `core`, including legacy compare-and-swap semantics, bitwise fetch operations, load/store behavior, and static atomic initialization.

## Important APIs/data structures
- `core::sync::atomic::*`.
- `AtomicBool`, `AtomicIsize`, `AtomicUsize`.
- `compare_and_swap`, `fetch_and`, `fetch_nand`, `fetch_or`, `fetch_xor`, `fetch_add`, `swap`, `load`, `store`.
- `Ordering::SeqCst`.
- Static atomics `S_FALSE`, `S_TRUE`, `S_INT`, `S_UINT`.

## Control flow
- Each test constructs or uses an atomic value, performs one or more operations with `SeqCst`, and asserts both returned old values and final stored values.
- `static_init` specifically mutates statically initialized atomics to prove they are correctly constructed and writable at runtime.

## Dependencies
- Direct dependency on `core::sync::atomic`.
- Uses only single-threaded tests; concurrency is not modeled.

## Integration points
- Covers low-level primitives used across synchronization, lazy initialization, counters, and lock-free internals.
- The static initialization test is important for targets where atomic mutability in statics has been fragile, as noted by the Android comment.

## Risks
- The file tests sequentially consistent semantics but not weaker orderings, so ordering bugs outside `SeqCst` are out of scope.
- `compare_and_swap` is legacy API coverage; newer compare-exchange semantics are not exercised here.
- Single-threaded assertions cannot expose true inter-thread visibility bugs.

## Test/build signals
- Confirms fetch operations return the previous value and update storage as documented.
- Static atomics are treated as supported runtime primitives.
- The Android-specific comment indicates the test exists partly as a platform regression guard.

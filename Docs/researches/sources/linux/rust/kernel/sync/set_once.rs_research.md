# Research: sources/linux/rust/kernel/sync/set_once.rs

## Purpose
This file implements `SetOnce<T>`, a thread-safe container that can transition from empty to initialized exactly once and then expose shared access for the rest of its lifetime.

## Important APIs/data structures
`SetOnce<T>` stores an `Atomic<u32>` state and `UnsafeCell<MaybeUninit<T>>`. State values are `0` for uninitialized, `1` for one populating writer, and `2` for initialized shared access. Public APIs are `new`, `as_ref`, `populate`, and `copy`.

## Control flow
`populate` uses `cmpxchg(0, 1, Relaxed)` to claim exclusive initialization. The winner writes the value and then stores `2` with `Release`. Readers call `as_ref`, load state with `Acquire`, and only project the value if it is `2`. `Drop` checks the state mutably and drops the stored value if initialized.

## Dependencies
The file depends on the crate atomic wrapper and ordering types, plus `UnsafeCell` and `MaybeUninit`.

## Integration points
`SetOnce` is suitable for late-bound global or per-object values that need one-time initialization without a full lock. It can be used from shared references, so it integrates with other kernel objects that are initialized in phases.

## Risks
If initialization panics or aborts after state `1`, the value remains permanently unavailable; kernel Rust generally avoids unwinding, but the state machine assumes the write and release store complete. Failed `populate` drops the incoming value immediately. `Sync` requires both `Send` and `Sync` because the stored value may be dropped on any thread.

## Test/build signals
The example covers empty, first populate, copy, and rejected second populate. Useful tests should stress concurrent `populate` attempts and verify that only one value is observed.

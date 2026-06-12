# Research: sources/linux/rust/kernel/revocable.rs

## Purpose

This file implements `Revocable<T>`, a pinned container whose inner object can be made inaccessible at runtime and then dropped once concurrent readers are quiescent. It targets objects that remain readable until a subsystem revokes them during teardown.

## Important APIs and Data Structures

`Revocable<T>` stores `is_available: AtomicBool` and pinned `Opaque<T>`. Access is represented by `RevocableGuard<'a, T>`, which owns an RCU read-side guard and dereferences to `T`. Public accessors include `try_access`, `try_access_with_guard`, `try_access_with`, unsafe `access`, `revoke`, and unsafe `revoke_nosync`.

## Control Flow

Construction initializes availability to true and pins the data. `try_access` acquires `rcu::read_lock`, checks `is_available`, and returns a guard if the object has not been revoked. `revoke_internal` swaps the availability flag to false; the first revoker optionally calls `synchronize_rcu` and then drops the object in place. `PinnedDrop` drops the data only if revocation has not already done so.

## Dependencies

The module depends on `sync::rcu` for read-side lifetime protection, `bindings::synchronize_rcu`, `Opaque<T>` for pinned storage, `pin_init` initialization helpers, and core atomic `AtomicBool` with relaxed ordering.

## Integration Points

Users can hide revocable subsystem objects behind `Revocable<T>` and expose fallible access through `try_access` or closure-scoped `try_access_with`. Callers that already hold an RCU guard can use `try_access_with_guard` to avoid nested guard management.

## Risks

Readers holding `RevocableGuard` must not sleep because revocation may wait on the RCU grace period. `revoke_nosync` is unsafe because callers must prove no readers exist. Relaxed atomic accesses rely on RCU and the single successful swap to protect drop ordering; misuse outside those assumptions can produce use-after-free.

## Test and Build Signals

The file includes doctest examples for guarded access before and after revocation, with and without an external RCU guard. Build validation also depends on pin projection and `PinnedDrop` checking from `pin_init`.

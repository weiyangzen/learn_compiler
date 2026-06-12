# Research: sources/linux/rust/kernel/sync/refcount.rs

## Purpose
This file wraps Linux `refcount_t` with Rust methods that preserve the kernel refcount saturation semantics. It is a low-level primitive for reference-counted kernel objects.

## Important APIs/data structures
`Refcount` is a transparent wrapper around `Opaque<bindings::refcount_t>`. `new` constructs an initial non-saturated value. Methods include `as_atomic`, `set`, `inc`, `dec`, and `dec_and_test`.

## Control flow
Construction uses `REFCOUNT_INIT` after a build-time assertion that the initial value is nonnegative. `as_ptr` exposes the wrapped C object internally. Increment/decrement operations delegate to `refcount_*` bindings. `dec_and_test` returns whether the count reached zero.

## Dependencies
The file depends on `build_assert`, the sync atomic wrapper, `Opaque`, and Linux refcount bindings.

## Integration points
This wrapper can back higher-level ownership types that need kernel refcount semantics rather than plain Rust atomics. `as_atomic` exists as an escape hatch for operations not yet represented by `refcount.h` bindings.

## Risks
`as_atomic` can bypass refcount hardening and is explicitly discouraged unless no safe refcount API exists. After `dec_and_test`, the reference to `Refcount` may no longer be usable if the containing object is freed; callers must structure code to avoid post-decrement use.

## Test/build signals
Build requires `REFCOUNT_INIT`, `refcount_set`, `refcount_inc`, `refcount_dec`, and `refcount_dec_and_test`. Tests should cover saturation-invalid initial values at compile time where possible and normal zero-detection behavior.

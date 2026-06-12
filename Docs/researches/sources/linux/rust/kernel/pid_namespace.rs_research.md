# Research: sources/linux/rust/kernel/pid_namespace.rs

## Purpose

This file wraps `struct pid_namespace` for Rust code that receives PID namespace pointers from the C kernel. It provides a transparent, reference-counted, thread-safe abstraction without creating namespaces itself.

## Important APIs/Data Structures

`PidNamespace` is `repr(transparent)` over `Opaque<bindings::pid_namespace>`. `as_ptr` returns the raw C pointer, and unsafe `from_ptr` casts a valid raw pointer into a Rust shared reference.

The type implements `AlwaysRefCounted` using `get_pid_ns` and `put_pid_ns`. It also implements `Send` and `Sync` based on the C-side synchronization/refcounting guarantees.

## Control Flow

The normal path is that C or another Rust wrapper provides a valid namespace pointer. `from_ptr` creates a borrowed reference without changing the refcount. If a caller stores it in `ARef`, `AlwaysRefCounted::inc_ref` increments the namespace refcount, and dropping that `ARef` eventually calls `dec_ref`, which invokes `put_pid_ns`.

## Dependencies

The file depends only on `bindings`, `sync::aref::AlwaysRefCounted`, `types::Opaque`, and `core::ptr::NonNull`.

## Integration Points

Any Rust wrapper around tasks, credentials, process state, or namespace-aware APIs can expose or retain PID namespace references through this type. It is intentionally small and suitable for embedding in higher-level abstractions that use `ARef`.

## Risks

`from_ptr` is unsafe because it does not validate nullness, lifetime, or refcount state. A borrowed `&PidNamespace` does not own a reference, so callers must ensure the C object remains alive. Incorrect pairing of C-owned references with `ARef::from_raw` elsewhere would leak or double-put the namespace. Send/Sync rely on C code correctly synchronizing mutable namespace internals.

## Test/Build Signals

Build signals are mostly layout compatibility and availability of `get_pid_ns`/`put_pid_ns` bindings. There are no local examples or tests. Runtime validation is delegated to the caller and C refcounting.

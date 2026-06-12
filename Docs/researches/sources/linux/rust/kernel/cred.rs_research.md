# Research: sources/linux/rust/kernel/cred.rs

## Purpose

This file wraps Linux `struct cred` for Rust code. It provides shared, refcounted credential access and simple read-only security identity helpers.

## Important APIs/data structures

- `Credential(Opaque<bindings::cred>)` is a transparent wrapper over C credentials.
- `unsafe Credential::from_ptr` borrows a valid credential pointer.
- `as_ptr` exposes the raw C pointer.
- `get_secid` calls into LSM security code to retrieve a security ID.
- `euid` returns the effective UID as `task::Kuid`.
- `AlwaysRefCounted` increments with `get_cred` and decrements with `put_cred`.

## Control flow

The wrapper does not allocate credentials. It borrows existing pointers or participates in generic `ARef`-style ownership through `AlwaysRefCounted`. Accessor methods call C APIs or read immutable credential fields under the type invariant that the credential remains valid.

## Dependencies

The file depends on `bindings`, `AlwaysRefCounted`, `task::Kuid`, and `Opaque`.

## Integration points

`Credential` can be used with the kernel Rust reference-counting abstractions. It provides a minimal Rust surface for security checks and identity reads without exposing mutable credential internals.

## Risks

`from_ptr` is unsafe because the caller must guarantee pointer validity for the returned lifetime. Credential fields are mostly immutable by kernel convention; any future mutable access would need stronger synchronization rules. Reference-count correctness depends on matching `get_cred`/`put_cred` through `AlwaysRefCounted`.

## Test/build signals

No local tests or examples are defined. Build signals are C binding availability for credential and security APIs.

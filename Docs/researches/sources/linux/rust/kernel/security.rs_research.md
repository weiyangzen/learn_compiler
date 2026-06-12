# Research: sources/linux/rust/kernel/security.rs

## Purpose

This file wraps selected Linux Security Module hooks for Rust code, especially Binder authorization checks and security-context string lookup.

## Important APIs and Data Structures

The Binder helpers are `binder_set_context_mgr`, `binder_transaction`, `binder_transfer_binder`, and `binder_transfer_file`. `SecurityCtx` owns a `bindings::lsm_context` returned by `security_secid_to_secctx` and releases it with `security_release_secctx`. It exposes `from_secid`, `is_empty`, `len`, and `as_bytes`.

## Control Flow

Each Binder helper forwards validated `Credential` and optional `File` raw pointers to the corresponding `security_binder_*` binding and translates the integer result with `to_result`. `SecurityCtx::from_secid` zero-initializes an `lsm_context`, calls the LSM conversion function, and stores it only after success. `as_bytes` handles null context pointers as an empty slice, otherwise builds a byte slice from the returned pointer and length. Drop releases the context.

## Dependencies

The module depends on `bindings`, `cred::Credential`, `fs::File`, and `error::{to_result, Result}`. It relies on the C LSM API to allocate and validate context memory.

## Integration Points

Rust Binder implementations can call these wrappers before privileged Binder operations. Audit, labeling, or procfs/debug output paths can use `SecurityCtx::from_secid` to render a security context as raw bytes without taking ownership of C memory manually.

## Risks

The context pointer and length are trusted from C after a successful call; misuse would be in the binding contract. `SecurityCtx` must not be cloned or manually duplicated without also duplicating the release ownership. Binder helpers assume shared references keep credentials and files refcounted.

## Test and Build Signals

There are no local tests in this file. Build signal comes from type checking against credential/file wrapper APIs and LSM binding availability; runtime coverage should exercise Binder permission paths and security context lookup/release.

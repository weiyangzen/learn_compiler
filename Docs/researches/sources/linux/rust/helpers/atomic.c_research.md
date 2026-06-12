# Research: sources/linux/rust/helpers/atomic.c

## Purpose
This file provides Rust-callable C helper coverage for atomic integer operations. It makes kernel macro or inline functionality visible to bindgen and to Rust code through `rust_helper_*` symbols.

## Important APIs/Data Structures
The main API surface wraps the `atomic_t` and `atomic64_t` API family including read/set, add/sub/inc/dec, bitwise operations, exchange, compare-exchange, conditional add, and test helpers across relaxed/acquire/release variants. Observed wrapper symbols include: rust_helper_atomic_read, rust_helper_atomic_read_acquire, rust_helper_atomic_set, rust_helper_atomic_set_release, rust_helper_atomic_add, rust_helper_atomic_add_return, rust_helper_atomic_add_return_acquire, rust_helper_atomic_add_return_release, rust_helper_atomic_add_return_relaxed, rust_helper_atomic_fetch_add, rust_helper_atomic_fetch_add_acquire, rust_helper_atomic_fetch_add_release, and 158 more wrappers. The helpers operate on the same C data structures as the underlying kernel API, so ownership, locking, and lifetime rules are inherited from those kernel types.

## Control Flow
The functions are direct wrappers over Linux atomic primitives, preserving the kernel memory-ordering suffix used by the function name. Each wrapper is intentionally thin: Rust calls the generated binding, the helper invokes the corresponding C primitive, and the result or side effect is returned without additional policy. This keeps behavioral authority in the existing kernel subsystem.

## Dependencies
The file includes or depends on: linux/atomic.h. It is also included by `helpers.c`, which defines `__rust_helper` for bindgen visibility or forced-inline compilation.

## Integration Points
`rust/Makefile` feeds `helpers.c` to bindgen with `rust_helper_.*` allowlisted, then post-processes generated names for Rust use. Higher-level Rust kernel modules call these wrappers from generated `bindings` rather than including this C file directly.

## Risks
Because the wrappers are thin, misuse risk mostly comes from Rust callers violating the underlying C API contract: wrong context, missing locks, invalid pointers, stale references, or incorrect ownership transfer. ABI drift in the wrapped C primitive can silently change Rust-side expectations unless the binding and wrapper are updated together.

## Test/Build Signals
Successful signals are helper bindgen generation, compilation of `helpers.o` or inline helper bitcode, and Rust crates linking calls to the generated helper binding. Runtime validation should follow the subsystem-specific kernel tests for atomic integer operations; build failures usually indicate missing headers, changed C signatures, or configuration guards that no longer match Rust callers.

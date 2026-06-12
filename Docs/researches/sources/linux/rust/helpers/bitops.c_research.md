# Research: sources/linux/rust/helpers/bitops.c

## Purpose
This file provides Rust-callable C helper coverage for bit operations and bit scanning. It makes kernel macro or inline functionality visible to bindgen and to Rust code through `rust_helper_*` symbols.

## Important APIs/Data Structures
The main API surface wraps `__set_bit`, `__clear_bit`, `set_bit`, `clear_bit`, and find-first/next bit or zero-bit helpers. Observed wrapper symbols include: rust_helper___set_bit, rust_helper___clear_bit, rust_helper_set_bit, rust_helper_clear_bit, _find_first_zero_bit, _find_next_zero_bit, _find_first_bit, _find_next_bit. The helpers operate on the same C data structures as the underlying kernel API, so ownership, locking, and lifetime rules are inherited from those kernel types.

## Control Flow
The non-atomic and atomic bit operation distinction follows the underlying kernel primitive. Each wrapper is intentionally thin: Rust calls the generated binding, the helper invokes the corresponding C primitive, and the result or side effect is returned without additional policy. This keeps behavioral authority in the existing kernel subsystem.

## Dependencies
The file includes or depends on: linux/bitops.h, linux/find.h. It is also included by `helpers.c`, which defines `__rust_helper` for bindgen visibility or forced-inline compilation.

## Integration Points
`rust/Makefile` feeds `helpers.c` to bindgen with `rust_helper_.*` allowlisted, then post-processes generated names for Rust use. Higher-level Rust kernel modules call these wrappers from generated `bindings` rather than including this C file directly.

## Risks
Because the wrappers are thin, misuse risk mostly comes from Rust callers violating the underlying C API contract: wrong context, missing locks, invalid pointers, stale references, or incorrect ownership transfer. ABI drift in the wrapped C primitive can silently change Rust-side expectations unless the binding and wrapper are updated together.

## Test/Build Signals
Successful signals are helper bindgen generation, compilation of `helpers.o` or inline helper bitcode, and Rust crates linking calls to the generated helper binding. Runtime validation should follow the subsystem-specific kernel tests for bit operations and bit scanning; build failures usually indicate missing headers, changed C signatures, or configuration guards that no longer match Rust callers.

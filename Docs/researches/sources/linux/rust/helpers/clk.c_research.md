# Research: sources/linux/rust/helpers/clk.c

## Purpose
This file provides Rust-callable C helper coverage for common clock framework operations. It makes kernel macro or inline functionality visible to bindgen and to Rust code through `rust_helper_*` symbols.

## Important APIs/Data Structures
The main API surface wraps clock put, enable/disable, prepare/unprepare, prepare_enable/disable_unprepare, get_rate, and set_rate. Observed wrapper symbols include: rust_helper_clk_put, rust_helper_clk_enable, rust_helper_clk_disable, rust_helper_clk_get_rate, rust_helper_clk_set_rate, rust_helper_clk_prepare, rust_helper_clk_unprepare, rust_helper_clk_prepare_enable, rust_helper_clk_disable_unprepare. The helpers operate on the same C data structures as the underlying kernel API, so ownership, locking, and lifetime rules are inherited from those kernel types.

## Control Flow
Rust clock abstractions use these to manage clock lifetimes and state transitions. Each wrapper is intentionally thin: Rust calls the generated binding, the helper invokes the corresponding C primitive, and the result or side effect is returned without additional policy. This keeps behavioral authority in the existing kernel subsystem.

## Dependencies
The file includes or depends on: linux/clk.h. It is also included by `helpers.c`, which defines `__rust_helper` for bindgen visibility or forced-inline compilation.

## Integration Points
`rust/Makefile` feeds `helpers.c` to bindgen with `rust_helper_.*` allowlisted, then post-processes generated names for Rust use. Higher-level Rust kernel modules call these wrappers from generated `bindings` rather than including this C file directly.

## Risks
Because the wrappers are thin, misuse risk mostly comes from Rust callers violating the underlying C API contract: wrong context, missing locks, invalid pointers, stale references, or incorrect ownership transfer. ABI drift in the wrapped C primitive can silently change Rust-side expectations unless the binding and wrapper are updated together.

## Test/Build Signals
Successful signals are helper bindgen generation, compilation of `helpers.o` or inline helper bitcode, and Rust crates linking calls to the generated helper binding. Runtime validation should follow the subsystem-specific kernel tests for common clock framework operations; build failures usually indicate missing headers, changed C signatures, or configuration guards that no longer match Rust callers.

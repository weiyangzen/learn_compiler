# Research: sources/linux/rust/helpers/io.c

## Purpose
This file provides Rust-callable C helper coverage for MMIO and I/O resource operations. It makes kernel macro or inline functionality visible to bindgen and to Rust code through `rust_helper_*` symbols.

## Important APIs/Data Structures
The main API surface wraps iounmap, read/write byte/word/long/quad, relaxed variants, resource_size, request/release memory region, and muxed region helpers. Observed wrapper symbols include: rust_helper_iounmap, rust_helper_readb, rust_helper_readw, rust_helper_readl, rust_helper_readq, rust_helper_writeb, rust_helper_writew, rust_helper_writel, rust_helper_writeq, rust_helper_readb_relaxed, rust_helper_readw_relaxed, rust_helper_readl_relaxed, and 10 more wrappers. The helpers operate on the same C data structures as the underlying kernel API, so ownership, locking, and lifetime rules are inherited from those kernel types.

## Control Flow
Rust drivers use this for memory-mapped I/O and resource reservation. Each wrapper is intentionally thin: Rust calls the generated binding, the helper invokes the corresponding C primitive, and the result or side effect is returned without additional policy. This keeps behavioral authority in the existing kernel subsystem.

## Dependencies
The file includes or depends on: linux/io.h, linux/ioport.h. It is also included by `helpers.c`, which defines `__rust_helper` for bindgen visibility or forced-inline compilation.

## Integration Points
`rust/Makefile` feeds `helpers.c` to bindgen with `rust_helper_.*` allowlisted, then post-processes generated names for Rust use. Higher-level Rust kernel modules call these wrappers from generated `bindings` rather than including this C file directly.

## Risks
Because the wrappers are thin, misuse risk mostly comes from Rust callers violating the underlying C API contract: wrong context, missing locks, invalid pointers, stale references, or incorrect ownership transfer. ABI drift in the wrapped C primitive can silently change Rust-side expectations unless the binding and wrapper are updated together.

## Test/Build Signals
Successful signals are helper bindgen generation, compilation of `helpers.o` or inline helper bitcode, and Rust crates linking calls to the generated helper binding. Runtime validation should follow the subsystem-specific kernel tests for MMIO and I/O resource operations; build failures usually indicate missing headers, changed C signatures, or configuration guards that no longer match Rust callers.

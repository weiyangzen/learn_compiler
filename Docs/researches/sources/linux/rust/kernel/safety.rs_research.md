# Research: sources/linux/rust/kernel/safety.rs

## Purpose

This file defines a small safety diagnostic API for checking unsafe-function preconditions during debug builds. It gives Rust kernel code a common macro for documenting and asserting caller obligations close to unsafe operations.

## Important APIs and Data Structures

The only exported API is `unsafe_precondition_assert!`. It accepts either a condition alone or a condition plus formatted message tokens, then expands to `core::debug_assert!` with a standardized `"unsafe precondition violated"` prefix.

## Control Flow

At macro expansion time, single-argument calls stringify the condition and forward to the internal arm. Message-bearing calls format through `kernel::prelude::fmt!`. The internal arm performs a debug assertion; when debug assertions are disabled, the assertion compiles away like ordinary `debug_assert!`.

## Dependencies

The macro depends on `core::debug_assert`, `core::stringify`, and the kernel prelude formatting macro for custom messages. It has no runtime state and no bindings dependency.

## Integration Points

Unsafe Rust APIs can call this macro before dereferencing raw pointers, indexing unchecked buffers, or relying on caller-supplied invariants. It complements `# Safety` documentation by making some obligations executable under `CONFIG_RUST_DEBUG_ASSERTIONS`.

## Risks

The macro is not a substitute for soundness checks in release builds because it may be compiled out. Conditions must not contain side effects that are required for correctness. Formatting-heavy messages should also be treated as debug-only diagnostics.

## Test and Build Signals

The file includes a doctest-style example for an unchecked buffer write. Build validation is mostly macro expansion and debug/release configuration behavior inherited from `debug_assert!`.

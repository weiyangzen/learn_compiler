# Research: sources/linux/rust/build_error.rs

## Purpose
This `no_std` Rust crate supplies the `rust_build_error` symbol used by compile-time assertion machinery. It lets Rust code express a path that must be optimized away or evaluated in const context, otherwise causing a build-time or panic-style failure.

## Important APIs/Data Structures
The central API is `pub const fn build_error(msg: &'static str) -> !`, exported as `rust_build_error`, marked `#[inline(never)]`, `#[cold]`, and `#[track_caller]`. It panics with the supplied message and never returns.

## Control Flow
When used in const evaluation, calling `build_error()` triggers a compile-time panic. In non-const code, the optimizer is expected to eliminate unreachable assertion-failure paths; if it cannot, the unresolved/exported error path makes the build fail or panics if executed.

## Dependencies
It depends only on Rust `core` panic support in a `#![no_std]` context. Kbuild compiles it as `build_error.o`; under `CONFIG_RUST_BUILD_ASSERT_ALLOW`, `exports.c` exports `rust_build_error` for modules.

## Integration Points
The kernel Rust `build_assert!` style APIs use this crate to enforce statically checkable conditions. It is linked into `kernel.o` users through the Rust Makefile dependency graph.

## Risks
If assertion expressions are not constant-folded as intended, builds can fail because `rust_build_error` remains reachable. Exporting the symbol under the allow configuration intentionally weakens that enforcement for modules, so callers must understand the configuration semantics.

## Test/Build Signals
Build signals are successful `build_error.o` compilation and successful consumers of Rust build assertions. Negative tests are build assertions that deliberately fail in const context or runtime paths that are not optimized away.

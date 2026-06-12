# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/simd-test-macro/Cargo.toml

## Purpose
This manifest defines the small proc-macro crate that provides the `#[simd_test]` attribute used across the `stdarch` test suite.

## Important APIs/Data Structures
The important manifest-level declarations are `proc-macro = true` in `[lib]` and dependencies on `proc-macro2` and `quote`. `test = false` disables this crate’s own unit-test target generation.

## Control Flow
There is no runtime control flow in a manifest. The effective build flow is that Cargo compiles this package as a proc-macro crate, then downstream test crates expand its attribute macros during compilation.

## Dependencies
Build dependencies are intentionally minimal: `proc-macro2` for token handling and `quote` for code generation. No runtime library dependencies are declared because proc-macro crates execute in the compiler process.

## Integration Points
The manifest is the packaging boundary for `src/lib.rs`, which exports the `simd_test` attribute used by many intrinsic test files. Setting `proc-macro = true` is the key integration point with the Rust compiler.

## Risks
This crate is tightly coupled to compiler token-stream behavior and environment variables read by the macro implementation. The absence of local tests in the manifest configuration means failures are usually discovered indirectly through downstream crates.

## Test/Build Signals
The strongest build signal is `proc-macro = true`, which confirms intended compilation mode. `test = false` signals that validation happens through consumers rather than standalone crate tests.

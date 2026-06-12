# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/lib.rs

## Purpose
This file is the crate root for `core_arch`. It establishes the crate-wide compiler feature requirements, no-std configuration, test-only dependencies, and the top-level export path that exposes architecture-specific modules through `arch`.

## Important APIs/Data Structures
- Crate attributes define a large unstable feature set, including SIMD representation, LLVM intrinsics, target-feature gates, `no_core`-adjacent internals, and documentation/test behavior.
- `#[path = "mod.rs"] mod core_arch;` makes `src/mod.rs` the actual implementation root while keeping this file as the public crate entry point.
- `pub use self::core_arch::arch;` is the key exported API surface from this file.
- Test-only `extern crate` declarations for `std`, `std_detect`, and `stdarch_test` establish the test harness ecosystem.
- A shared import set from `core::{ffi, hint, intrinsics, marker, mem, ops, ptr, sync}` is made available crate-wide.

## Control Flow
- There is no runtime control flow here; the file is dominated by compile-time configuration.
- The crate is configured as `#![no_std]` and `#![unstable(feature = "stdsimd", issue = "27731")]`.
- Test builds receive extra unstable features and extra crates through `cfg(test)` and `cfg_attr(test, ...)`.
- Documentation test attributes force warnings to fail while selectively allowing dead code and unused locals in doctest contexts.

## Dependencies
- Directly depends on `core`.
- Test builds additionally depend on `std`, `std_detect`, and `stdarch_test`.
- The included documentation file `core_arch_docs.md` is part of the crate-level docs surface.
- The real implementation tree is delegated to `src/mod.rs` through the `#[path]` indirection.

## Integration Points
- Every architecture module, macro, and intrinsic implementation in the crate ultimately hangs off this root through `core_arch`.
- External consumers are expected to reach the platform-specific API through the re-exported `arch` module.
- The feature-gate list reflects integration with rustc-internal and nightly-only facilities; this crate is not meant to compile in a stable, minimal environment.

## Risks
- The crate root is tightly coupled to unstable compiler features. Any nightly feature removal, rename, or semantic change can break the build before module code is even compiled.
- The permissive `allow(...)` list reduces noise but also increases the chance that structural issues remain unnoticed in low-level code.
- The `#[path = "mod.rs"]` indirection is small but non-obvious; tooling or maintainers can miss where the real module tree begins.

## Test/Build Signals
- The file carries strong build policy signals: `#![deny(clippy::missing_inline_in_public_items)]`, `#![no_std]`, and explicit nightly feature gates.
- Test configuration is first-class, with dedicated extern crates and extra feature enablement only under `cfg(test)`.
- The root-level documentation/test attributes indicate that documentation quality and warning cleanliness are part of the build contract, not an afterthought.

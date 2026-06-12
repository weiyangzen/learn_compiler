# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/mod.rs

## Purpose
This file is the top-level module organizer for `core_arch` within stdarch. It defines the public architecture-facing surface under `core::arch`, wires that surface to internal per-architecture implementations, and uses conditional compilation plus stability attributes to expose only the modules relevant to a target or to documentation builds.

## Important APIs/data structures
The primary public API is `pub mod arch`, which re-exports platform-specific intrinsic modules:

- `x86`
- `x86_64`
- `arm`
- `aarch64`
- `wasm32`
- `mips`
- `mips64`
- `powerpc`
- `powerpc64`
- `nvptx`

Each public submodule is a thin façade that does `pub use crate::core_arch::<arch>::*;` with architecture-specific `#[cfg]`, `#[doc(cfg(...))]`, and stability markers.

The internal module graph is also declared here:

- helper modules: `macros`, `acle`, `simd`, `simd_llvm`
- implementation modules: `x86`, `x86_64`, `aarch64`, `arm`, `wasm32`, `mips`, `powerpc`, `powerpc64`, `nvptx`

There are no runtime data structures. The file is a compile-time routing table implemented through module declarations and re-exports.

## Control flow
There is no runtime control flow. The meaningful control flow is compile-time configuration:

1. `#[macro_use] mod macros;` makes helper macros available to the rest of `core_arch`.
2. Architecture modules are declared conditionally based on `target_arch` or `doc`.
3. Inside `pub mod arch`, matching public submodules are conditionally compiled.
4. Each public submodule re-exports the corresponding internal implementation module.

The `doc` fallback in many `#[cfg(any(..., doc))]` gates is important: it allows rustdoc to build documentation for architectures that are not the current host target.

The `aarch64` public module is slightly special because it re-exports both `aarch64::*` and `arm::*`, reflecting shared ARM-family intrinsic exposure on AArch64.

## Dependencies
This file depends on the surrounding stdarch crate layout:

- internal modules such as `crate::core_arch::x86`, `crate::core_arch::mips`, and `crate::core_arch::nvptx`
- stability infrastructure attributes like `#[stable]` and `#[unstable]`
- rustdoc conditional documentation support via `#[doc(cfg(...))]`
- target configuration values from the compiler

The long `wasm32` documentation block also points readers to external WebAssembly proposals and Rust issue tracking, but those links are documentation dependencies rather than code dependencies.

## Integration points
This module is the integration seam between user code and implementation-specific intrinsic modules. External users import through `core::arch::<arch>` or the analogous standard-library path, while internal architecture modules stay grouped behind a single routing layer.

It also integrates documentation and stability policy:

- stable x86/x86_64 exposure
- unstable exposure for ARM, MIPS, PowerPC, and NVPTX
- doc-time inclusion for non-host architectures

The internal `mod` declarations at the bottom must stay aligned with the public `arch` re-export modules above. A mismatch would either hide an implementation or expose a module that does not compile for a target.

## Risks
The main risk is configuration drift. This file duplicates architecture knowledge in two places: public re-export modules and internal `mod` declarations. If one side is edited without the other, specific targets can fail to compile or disappear from docs.

Another risk is policy inconsistency across architectures. Stability attributes, `doc(cfg)` annotations, and `target_arch` predicates need to stay synchronized with the actual support level of the underlying modules. Because this file is the public entry point, mistakes here directly affect downstream API visibility.

The `wasm32` section embeds substantial guidance about feature flags and deployment tradeoffs. That documentation can become stale independently of the module wiring, so maintenance burden is higher than in a purely structural file.

## Test/build signals
This file has no executable logic, so its signals come from compile and documentation behavior:

- target-specific builds succeeding only when the correct internal modules are available
- rustdoc builds succeeding for gated architectures due to the `doc` clauses
- API stability checks and feature gating behaving as declared by the attributes

Failures here would typically surface as unresolved modules, missing exports, incorrect doc visibility, or stability/feature-gate errors rather than runtime bugs.

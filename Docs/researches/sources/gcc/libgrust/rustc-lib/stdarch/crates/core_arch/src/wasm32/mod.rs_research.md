# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/wasm32/mod.rs

## Purpose
This is the wasm32 architecture module root for the listed subset. It assembles the wasm atomic, SIMD128, and memory intrinsic submodules and defines the `unreachable()` intrinsic.

## Important APIs/Data Structures
- `mod atomic;` and `pub use self::atomic::*;` are gated by `#[cfg(any(target_feature = "atomics", doc))]`.
- `mod simd128;` and `pub use self::simd128::*;` expose the wasm SIMD instruction set wrapper.
- `mod memory;` and `pub use self::memory::*;` expose linear-memory size/grow helpers.
- `pub unsafe fn unreachable() -> !` is the locally defined intrinsic.

## Control Flow
- Runtime behavior is trivial: `unreachable()` immediately calls `crate::intrinsics::abort()`.
- The important flow is compile-time composition through conditional submodule inclusion and re-exports.

## Dependencies
- Depends on sibling files `atomic.rs`, `simd128.rs`, and `memory.rs`.
- Uses `crate::intrinsics::abort()` in `unreachable()`.
- Test-only dependency is `stdarch_test::assert_instr`.

## Integration Points
- This file is the aggregator that shapes the public `core_arch::arch::wasm32` API from the listed subset.
- Feature-gated exports mean consumers see different surfaces depending on whether the wasm atomics proposal is enabled.

## Risks
- Public API shape is target-feature-sensitive.
- `unreachable()` is intentionally divergent and unsafe, so accidental execution is fatal.
- Because this module simply re-exports submodules, maintenance mistakes in sibling files propagate directly into the public wasm32 namespace.

## Test/Build Signals
- `unreachable()` has an `assert_instr(unreachable)` codegen check and is marked stable since `1.37.0`.
- There is no local `tests` module; tests live in the constituent submodules, especially `simd128.rs`.

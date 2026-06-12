# Research: sources/gcc/libgrust/rustc-lib/core/src/intrinsics.rs

## Purpose
This module is the `core` crate's declaration and wrapper layer for compiler intrinsics. It exposes unstable low-level operations that the compiler or standard-library internals can bind to directly, while documenting the stable library equivalents where they exist. The file also contains a few safe-ish wrapper functions around raw memory operations such as `copy_nonoverlapping`, `copy`, and `write_bytes`, plus debug-only validation helpers.

## Important APIs/data structures
- `extern "rust-intrinsic"` blocks define a very large intrinsic surface, including atomic compare-exchange/load/store/swap families, fences, volatile and prefetch operations, optimizer hints like `unreachable`, `assume`, `likely`, and type/layout intrinsics like `size_of`, `type_name`, `type_id`, and `transmute`.
- `pub use crate::ptr::drop_in_place` re-exports the former intrinsic name as a deprecated alias to the stable pointer API.
- `is_aligned_and_not_null<T>(ptr)` checks the local debug precondition that a pointer is both non-null and aligned for `T`.
- `is_nonoverlapping<T>(src, dst, count)` computes whether two memory regions are disjoint by multiplying `count` by `size_of::<T>()` and comparing absolute pointer distance.
- `pub unsafe fn copy_nonoverlapping<T>(src, dst, count)` is the public wrapper around the intrinsic `copy_nonoverlapping`.
- `pub unsafe fn copy<T>(src, dst, count)` is the public wrapper around the intrinsic `copy`.
- `pub unsafe fn write_bytes<T>(dst, val, count)` is the public wrapper around the intrinsic `write_bytes`.

## Control flow
- The file is mostly declarative: the two `extern "rust-intrinsic"` blocks publish symbol signatures and rely on rustc/codegen for implementation.
- The wrapper helpers are the main executable logic.
- `copy_nonoverlapping` performs debug-only contract checks for alignment, non-nullness, and non-overlap. If any check fails under `cfg!(debug_assertions)`, it calls `abort()` instead of panicking to reduce codegen impact, then forwards to the intrinsic.
- `copy` performs a smaller debug-only check, validating only alignment and non-nullness because overlap is allowed, then forwards to the intrinsic.
- `write_bytes` uses `debug_assert!` for alignment/non-nullness and then forwards to the intrinsic.
- `is_nonoverlapping` uses checked multiplication to detect `count * size_of::<T>()` overflow before comparing ranges, so its overlap predicate itself will panic on impossible size calculations instead of silently wrapping.

## Dependencies
- Uses `crate::mem` for `align_of` and `size_of`.
- Uses `crate::marker::DiscriminantKind` for intrinsic signatures elsewhere in the file.
- Uses `crate::sync::atomic` imports only for intra-doc references when target atomics are available.
- Depends on compiler support in `rustc_codegen_llvm` and const-eval support in `rustc_mir`, as called out in the module docs.
- The wrappers depend on the intrinsic `abort()` for debug-failure termination.

## Integration points
- Serves as the unstable bridge between `core` and the compiler backend's intrinsic lowering.
- Documents the intended stable replacement APIs, so many consumers should route through `core::ptr`, `core::mem`, `core::hint`, `core::any`, or `core::sync::atomic` instead of calling these directly.
- The three public memory wrappers are effectively part of the implementation path used by higher-level pointer utilities and any std/core internal code that still relies on the intrinsic-level entry points.
- Const-stability attributes such as `#[rustc_const_stable]` and `#[rustc_const_unstable]` tie this file into compile-time evaluation policy.

## Risks
- Nearly every intrinsic here is unsafe or semantically compiler-specific; misuse can produce immediate undefined behavior, not recoverable errors.
- `copy_nonoverlapping`, `copy`, and `write_bytes` all rely on the caller to uphold validity, provenance, and aliasing rules; the debug checks are partial and disappear in release builds.
- `write_bytes` is especially easy to misuse because bytewise initialization can create invalid values for types with niche or pointer invariants.
- Optimizer intrinsics like `unreachable` and `assume` convert violated assumptions into undefined behavior, so incorrect invariants can miscompile unrelated code.
- The intrinsic list is unstable by design. Changes in constness, availability, or semantics are part of language/compiler coordination, not ordinary library evolution.

## Test/build signals
- The file carries crate/module stability metadata such as `#![unstable(feature = "core_intrinsics", issue = "none")]`, plus many per-item `#[stable]`, `#[unstable]`, `#[rustc_const_stable]`, and `#[rustc_const_unstable]` markers.
- Extensive doctest-style examples are embedded for `copy_nonoverlapping`, `copy`, `write_bytes`, and `transmute`, which act as usage documentation and expected behavior signals.
- There is no local `mod tests` block in the inspected file; validation is primarily via compiler integration, doctests, and debug assertions in the wrappers.

# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/x86/sse3.rs

## Purpose
This file implements the SSE3 additions on top of the existing x86 SIMD layer. Compared with `sse2.rs`, it is compact and focused: horizontal add/subtract operations, add-subtract fused lane patterns, one unaligned load variant optimized for cache-line crossing, and duplication helpers for floating-point lanes. Its job is to expose the SSE3-specific intrinsic API without re-implementing the broader SIMD substrate.

## Important APIs and Data Structures
- Public intrinsics include `_mm_addsub_ps`, `_mm_addsub_pd`, `_mm_hadd_pd`, `_mm_hadd_ps`, `_mm_hsub_pd`, `_mm_hsub_ps`, `_mm_lddqu_si128`, `_mm_movedup_pd`, `_mm_loaddup_pd`, `_mm_movehdup_ps`, and `_mm_moveldup_ps`.
- The file uses `__m128`, `__m128d`, and `__m128i` from `x86::*` as the externally visible vector types.
- Lane-rearrangement helpers come from `simd_llvm::{simd_shuffle2, simd_shuffle4}` and are used for the duplication intrinsics that can be expressed as simple shuffles rather than dedicated LLVM calls.
- The `extern "C"` block binds directly to LLVM intrinsics for the arithmetic/horizontal operations and `lddqu`, using link names like `llvm.x86.sse3.addsub.ps` and `llvm.x86.sse3.ldu.dq`.

## Control Flow
Each intrinsic is a short wrapper guarded by `#[target_feature(enable = "sse3")]`. There are two main implementation patterns:
- Direct LLVM dispatch for operations with first-class backend support, such as `addsubps`, `haddpd`, `hsubps`, and `lddqu`.
- Pure lane shuffle for duplication intrinsics:
  - `_mm_movedup_pd` duplicates the low `f64` lane with `simd_shuffle2(a, a, [0, 0])`.
  - `_mm_movehdup_ps` duplicates odd-indexed `f32` lanes with `simd_shuffle4(a, a, [1, 1, 3, 3])`.
  - `_mm_moveldup_ps` duplicates even-indexed `f32` lanes with `simd_shuffle4(a, a, [0, 0, 2, 2])`.

`_mm_loaddup_pd` does not implement its own load path; it delegates to `_mm_load1_pd`, making this file an extension layer that reuses base SSE2 functionality where possible.

## Dependencies
- `crate::core_arch::{simd::*, simd_llvm::{simd_shuffle2, simd_shuffle4}, x86::*}` supplies vector types and shuffle primitives.
- `crate::mem::transmute` is used for `_mm_lddqu_si128`, where the raw LLVM return type is reinterpreted as `__m128i`.
- Under test configuration, the file depends on `stdarch_test::{assert_instr, simd_test}` and on helper constructors/assertions imported through `crate::core_arch::x86::*`.
- The file implicitly depends on SSE2-defined helpers such as `_mm_load1_pd`, reflecting the layered organization of x86 feature modules.

## Integration Points
- This module extends the same `core_arch` x86 intrinsic namespace consumed by Rust `std::arch` users.
- It integrates upward by adding SSE3-only functionality while relying downward on pre-existing vector types and some earlier intrinsic helpers.
- Its tests are wired into the shared SIMD test harness with `#[simd_test(enable = "sse3")]`, indicating CPU-feature-gated execution.
- `assert_instr` annotations provide codegen expectations for LLVM lowering, which is especially relevant because these wrappers are otherwise almost logic-free.

## Risks
- The APIs are `unsafe`, so callers still carry CPU-feature and pointer-validity responsibilities, especially for `_mm_lddqu_si128`.
- Because most functions are thin wrappers over LLVM intrinsics, semantic correctness depends strongly on backend lowering and type correspondence between Rust wrapper types and LLVM vector signatures.
- `_mm_loaddup_pd` depends on another module’s helper rather than a local implementation, so regressions in the reused SSE2 path would affect this module indirectly.
- Shuffle-based duplication intrinsics are simple but rely on exact lane ordering conventions; mistakes would manifest as silent wrong-lane duplication rather than crashes.

## Test/Build Signals
- The file has a complete local test module covering every public intrinsic in the file.
- Tests check both arithmetic behavior and duplication/lane-layout semantics, which is important because these APIs are mostly about lane placement rather than complex control flow.
- `assert_instr` annotations verify expected instruction selection for each wrapper, providing a build/codegen signal in addition to runtime validation.
- The relatively small file size and one-test-per-intrinsic pattern suggest this module is intentionally narrow and easy to audit, with most complexity delegated to LLVM or lower-level shared helpers.

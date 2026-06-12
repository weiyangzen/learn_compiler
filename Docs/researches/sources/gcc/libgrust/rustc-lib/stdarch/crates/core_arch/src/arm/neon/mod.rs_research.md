# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/arm/neon/mod.rs

## Purpose
This file is the hand-written portion of the ARMv7 NEON intrinsic surface in `core_arch`. It defines NEON vector wrapper types, declares LLVM-backed foreign intrinsics, exports the generated intrinsic set, and implements a focused set of wrappers and helper intrinsics that are not emitted entirely by generation.

## Important APIs/Data Structures
- `mod generated;` and `pub use self::generated::*;` make the generated NEON bindings part of the public module surface.
- `types!` declares the core NEON SIMD newtypes such as `int8x8_t`, `uint8x16_t`, `float32x4_t`, and related polynomial/vector forms with `#[repr(simd)]`.
- Aggregate table containers `int8x8x{2,3,4}_t`, `uint8x8x{2,3,4}_t`, and `poly8x8x{2,3,4}_t` model the multi-register table operands used by `vtbl*` and `vtbx*`.
- `extern "C"` blocks bind Rust wrappers to LLVM intrinsic names for ARM and AArch64, including arithmetic (`vabs_*`), pairwise reductions (`vpmin*`, `vpmax*`, `vpadd*`), reciprocal-square-root estimate, narrowing, loads, and table lookups.
- Public wrappers include several families:
  - Basic arithmetic/reduction wrappers such as `vabs_*`, `vpadd_*`, `vpmin_*`, `vpmax_*`, `vqmovn_u64`, `vminq_f32`, `vmaxq_f32`.
  - Table lookup wrappers `vtbl{1,2,3,4}_{s8,u8,p8}` and `vtbx{1,2,3,4}_{s8,u8,p8}`.
  - Lane/immediate-sensitive helpers such as `vgetq_lane_u64`, `vget_lane_u8`, `vshrq_n_u8`, `vshlq_n_u8`, `vextq_{s8,u8}`.
  - Reinterpret, duplicate, load, and conversion helpers such as `vreinterpret*`, `vdupq_*`, `vmovq_n_u8`, `vld1q_*`, `vld1q_dup_f32`, `vcvtq_*`.

## Control Flow
- Module initialization is mostly declarative: generated bindings are imported first, then type declarations and foreign declarations establish the ABI layer.
- Most public intrinsic wrappers are one-step adapters that enforce target features and call an LLVM binding directly.
- Several helpers implement behavior in Rust rather than delegating to LLVM:
  - `vget*` functions validate lane immediates with `assert!` and use `simd_extract`.
  - `vshrq_n_u8` and `vshlq_n_u8` guard immediate ranges and build result vectors lane by lane.
  - `vextq_{s8,u8}` validates `n`, then selects a concrete `simd_shuffle16` pattern via a `match`.
  - `vld1q_s8`/`vld1q_u8` use `ptr::read`, while some ARM-only loads call explicit LLVM load intrinsics with alignment arguments.
  - Reinterpret helpers are plain `transmute`.
- Testing is split into two layers:
  - An inline `tests` module exercises loads, conversions, lane extraction, arithmetic helpers, and some reductions using `stdarch_test::simd_test` and shared helpers from `arm::test_support`.
  - `mod table_lookup_tests;` is conditionally included for test builds on little-endian targets.

## Dependencies
- Internal dependencies: `generated`, `crate::core_arch::simd_llvm::*`, `crate::hint::unreachable_unchecked`, `crate::mem::transmute`, and `crate::ptr`.
- Test-only dependencies: `stdarch_test::{assert_instr, simd_test}` and `crate::core_arch::arm::test_support::*`.
- Architecture gating is pervasive through `#[cfg(target_arch = "arm")]`, `#[cfg(target_arch = "aarch64")]`, `#[cfg(target_endian = "little")]`, and `#[target_feature(enable = "neon")]` or `v7`.

## Integration Points
- This module is part of the crate’s architecture export path and is intended to be surfaced through the ARM and AArch64 `core_arch` trees.
- The generated NEON definitions and the hand-written wrappers share one namespace, so callers see a unified intrinsic API.
- The table lookup tuple structs are purpose-built integration points for the `vtbl*`/`vtbx*` APIs and for the external test matrix in `table_lookup_tests.rs`.
- The test module depends on `arm/test_support.rs` to convert scalar reference functions into vector-oriented assertions.

## Risks
- The file is heavily `unsafe`: ABI mismatches, `transmute` misuse, bad pointers, or calling without the required target features would all be unsound or produce undefined behavior.
- Immediate-operand helpers mix `assert!` and `unreachable_unchecked()`. In optimized builds, invalid immediates can become UB rather than returning a recoverable error.
- Table lookup intrinsics are restricted to little-endian ARM, so portability is intentionally narrow.
- The float-to-int conversion helpers explicitly note undefined behavior on overflow; the file preserves LLVM/Clang semantics rather than adding guards.
- The module couples directly to specific LLVM intrinsic names. Backend or naming changes would break codegen even if the Rust signatures remained unchanged.

## Test/Build Signals
- Many public wrappers carry `#[cfg_attr(test, assert_instr(...))]`, signaling that codegen shape is part of the contract, not just observable results.
- `#[simd_test(enable = "neon")]` marks runtime-style validation across many helpers and arithmetic intrinsics.
- Comments document known backend behavior, including places where GCC/Clang emit `ldr` instead of a NEON mnemonic and where ARM-side `assert_instr` coverage is still blocked by upstream issues.
- `table_lookup_tests.rs` is only compiled into tests on little-endian targets, reinforcing that lookup semantics are explicitly validated where the implementation is enabled.

# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/x86_64/avx2.rs

## Purpose
This file provides the x86_64 AVX2 intrinsic for extracting a 64-bit lane from a 256-bit integer vector. Like the companion AVX insert helper, it is implemented through generic SIMD extraction rather than a dedicated machine intrinsic wrapper.

## Important APIs/Data Structures
- `_mm256_extract_epi64(a: __m256i, imm8: i32) -> i64` is the only public API.
- The implementation converts `__m256i` to `i64x4` and uses `simd_extract` to read one lane.
- The lane selector is an immediate-style `imm8`, but only the low two bits matter because the vector has four lanes.

## Control Flow
- The function enforces a compile-time-constant selector with `#[rustc_args_required_const(1)]`.
- It masks `imm8` with `& 3`, then matches over the four possible lane numbers and calls `simd_extract` with the chosen index.
- The selected `i64` is returned directly; no `transmute` is needed because the result is scalar.

## Dependencies
- Imports `crate::core_arch::{simd_llvm::*, x86::*}`.
- Uses generic SIMD extraction instead of an x86-specific `extern` intrinsic.
- The test module pulls the public `crate::core_arch::arch::x86_64::*` API and uses `stdarch_test::simd_test`.

## Integration Points
- This is the extraction counterpart to the AVX insert helper in `x86_64/avx.rs`.
- It integrates cleanly with `_mm256_setr_epi64x` in tests and with higher-level code that needs scalar inspection of AVX2 integer vectors.
- The immediate-constant requirement is part of the caller contract and mirrors Intel intrinsic conventions.

## Risks
- As with the AVX insert helper, there is no dedicated instruction mapping, so final lowering depends on generic SIMD backend behavior.
- Selector masking can conceal caller bugs by coercing invalid `imm8` values into the valid `0..=3` range.
- The module is tiny, which keeps complexity low, but also means there is little internal redundancy if the generic extraction pattern regresses.

## Test/Build Signals
- One `#[simd_test(enable = "avx2")]` verifies lane extraction from position `3`.
- The source comment explicitly states that the intrinsic has no corresponding instruction, which is the main build/codegen caveat for this module.

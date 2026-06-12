# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/x86/avx512ifma.rs

## Purpose
This file exposes AVX-512 IFMA52 x86 intrinsics for fused multiply-add on packed 52-bit unsigned integers stored inside 64-bit lanes. It provides 128-bit, 256-bit, and 512-bit entry points and maps Rust APIs onto LLVM AVX-512 IFMA intrinsics.

## Important APIs/Data Structures
- `_mm512_madd52hi_epu64`, `_mm512_madd52lo_epu64` for 512-bit lanes.
- `_mm256_madd52hi_epu64`, `_mm256_madd52lo_epu64` for 256-bit lanes.
- `_mm_madd52hi_epu64`, `_mm_madd52lo_epu64` for 128-bit lanes.
- `__m128i`, `__m256i`, `__m512i` come from the shared `x86` module and carry the packed lane values.
- `extern "C"` bindings connect each wrapper to a specific LLVM symbol such as `llvm.x86.avx512.vpmadd52l.uq.512`.

## Control Flow
Each public intrinsic is a thin unsafe wrapper:
- `#[target_feature]` enforces the required CPU features.
- The wrapper forwards directly to the matching LLVM intrinsic binding.
- No extra masking, branching, or lane shuffling is done in Rust.

## Dependencies
- `crate::core_arch::x86::*` for vector register types and test helpers.
- LLVM backend symbols for `vpmadd52luq` and `vpmadd52huq`.
- `stdarch_test::{assert_instr, simd_test}` under `#[cfg(test)]`.

## Integration Points
- Re-exported by `x86/mod.rs`, so consumers reach these APIs through the top-level x86 intrinsic module.
- The 128-bit and 256-bit forms depend on `avx512vl` in addition to `avx512ifma`, which matters for runtime feature detection and call-site gating.
- Tests use `_mm*_set1_epi64[x]` constructors and `assert_eq_m128i/m256i/m512i`, showing tight coupling to the shared x86 vector support layer.

## Risks
- All functions are `unsafe` and rely on callers to respect target-feature requirements.
- Semantics assume only the low 52 bits of each 64-bit lane are meaningful inputs; callers can misuse wider values without Rust-side validation.
- The final test `test_mm_madd52lo_epu64` calls `_mm_madd52hi_epu64` instead of the low-half intrinsic, so the low 128-bit wrapper is not actually covered by that test.

## Test/Build Signals
- Every public wrapper has `assert_instr(...)` coverage to check code generation.
- There are runtime `simd_test` cases for all width variants, using concrete arithmetic expectations.
- Test gating mirrors the target-feature contracts: `avx512ifma` for 512-bit, `avx512ifma,avx512vl` for 128/256-bit forms.

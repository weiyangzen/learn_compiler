# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/x86/avx2.rs

## Purpose

This file implements the Rust `core_arch` AVX2 intrinsic layer for x86/x86_64. It exposes a large set of `pub unsafe fn` wrappers that map Rust SIMD vector types such as `__m128i`, `__m256i`, `__m128`, `__m256`, `__m128d`, and `__m256d` onto AVX2 integer, shuffle, permute, gather, mask-load/store, and lane-manipulation instructions. The module is primarily a compatibility and lowering layer: it gives Rust callers stable intrinsic names while delegating the real machine-code selection to LLVM AVX2 builtins or to carefully structured constant-lane shuffle expressions.

## Important APIs and Data Structures

The public API surface is broad, with 194 exported `pub unsafe fn` intrinsics in this file. Most follow Intel intrinsic naming, including arithmetic (`_mm256_add_epi*`, `_mm256_sub_epi*`, `_mm256_mul*`), comparisons (`_mm256_cmpeq_epi*`, `_mm256_cmpgt_epi*`), pack/unpack and blends (`_mm256_blend*`, `_mm256_pack*`, `_mm256_unpack*`), variable and immediate shifts (`_mm256_sll*`, `_mm256_sra*`, `_mm256_srl*`, `_mm*_sllv_*`, `_mm*_srlv_*`, `_mm*_srav_*`), gather operations, and extraction/insertion helpers.

Core data structures and representation choices:

- AVX/AVX2 vector wrapper types from `crate::core_arch::x86::*`, especially `__m128i`, `__m256i`, `__m128`, `__m256`, `__m128d`, and `__m256d`.
- Internal lane-typed SIMD vectors from `crate::core_arch::simd::*`, such as `i8x32`, `u8x32`, `i16x16`, `u16x16`, `i32x8`, `u32x8`, `i64x4`, and `u64x4`.
- Raw transmutation via `mem::transmute`, used to move between public wrapper types and internal lane vectors after operations are applied.
- Imported generic SIMD ops from `simd_llvm::*` and `simd::*`, including `simd_add`, `simd_saturating_add`, `simd_shuffle4`, `simd_shuffle8`, `simd_shuffle16`, `simd_shuffle32`, `simd_extract`, and the const-immediate helper macro `constify_imm8!`.
- An `extern "C"` block at the end of the file that binds many `llvm.x86.avx2.*` symbols such as `pabs*`, `pavg*`, `pgather*`, `permps`, `permd`, `vperm2i128`, `maskload*`, and `maskstore*`.

The file also contains 188 `#[simd_test(enable = "avx2")]` unit-style tests under `#[cfg(test)]`, plus `#[cfg_attr(test, assert_instr(...))]` annotations on many public functions to verify expected instruction selection.

## Control Flow

The dominant control-flow pattern is thin wrapping:

1. Accept a public wrapper type such as `__m256i`.
2. Reinterpret it with lane-specific accessors like `.as_i32x8()` or `.as_u8x32()`.
3. Invoke either a generic SIMD operation or an LLVM AVX2 intrinsic binding.
4. `transmute` the result back into the public wrapper type.

Examples of this pattern include `_mm256_abs_epi32`, `_mm256_add_epi16`, `_mm256_avg_epu8`, `_mm256_cmpeq_epi64`, `_mm256_mullo_epi32`, and `_mm256_sad_epu8`.

The interesting exceptions are the immediate-controlled shuffle and extraction operations, which cannot pass arbitrary runtime selectors into `simd_shuffle*`. Those functions build explicit control flow around constant-expanded cases:

- `_mm256_alignr_epi8` normalizes the byte-shift amount, handles out-of-range shifts with zero-filling, and then dispatches through a `match` that hardcodes a `simd_shuffle32` selector for each supported byte offset.
- `_mm256_blend_epi32`, `_mm256_blend_epi16`, `_mm256_shuffle_epi32`, `_mm256_shufflehi_epi16`, `_mm256_shufflelo_epi16`, `_mm256_permute4x64_epi64`, and `_mm256_permute4x64_pd` decode immediate bits with nested macros and `match` trees so each path feeds compile-time constants into `simd_shuffle*`.
- `_mm256_extracti128_si256`, `_mm256_inserti128_si256`, `_mm256_extract_epi8`, `_mm256_extract_epi16`, and `_mm256_extract_epi32` require constant immediates and use `constify_imm8!` or constant-index extraction helpers to preserve the CPU intrinsic contract.
- Gather APIs such as `_mm_i32gather_epi32` and `_mm256_mask_i64gather_pd` convert the typed base pointer to `*const i8`, reinterpret mask and offsets into lane vectors, and use `constify_imm8!(scale, ...)` to choose the correct LLVM gather builtin for a compile-time scale factor.

The overall file is organized as a long sequence of intrinsic wrappers, followed by one centralized `extern "C"` declaration block for LLVM bindings, and then a large `#[cfg(test)] mod tests` section that exercises functional behavior under AVX2.

## Dependencies

Direct dependencies inside the file:

- `crate::core_arch::{simd::*, simd_llvm::*, x86::*}` for vector types, reinterpretation helpers, generic SIMD operators, and x86 helper intrinsics such as `_mm_setzero_*` or `_mm256_set1_*`.
- `crate::mem::transmute` for representation conversion.
- `stdarch_test::assert_instr` behind `#[cfg(test)]` to assert generated instruction mnemonics.
- `stdarch_test::simd_test` inside the test module to gate execution on AVX2-capable test environments.

Backend and toolchain dependencies:

- LLVM AVX2 intrinsic symbols exposed through `#[link_name = "llvm.x86.avx2.*"]`.
- Rust target-feature support via `#[target_feature(enable = "avx2")]`.
- Rust stability attributes such as `#[stable(feature = "simd_x86", since = "1.27.0")]`.
- Compile-time argument enforcement through `#[rustc_args_required_const(...)]`.

This file depends on surrounding `core_arch` modules to define vector constructors, comparison helpers, and test assertions; by itself it is not an executable unit.

## Integration Points

This module sits at the boundary between Rust’s stable x86 intrinsic API and LLVM’s code generation model.

- Upstream callers import these intrinsics from `std::arch::x86` or `std::arch::x86_64`, with this file providing the actual implementation body for the AVX2 subset.
- The public wrapper signatures integrate with other `core_arch` x86 modules through shared vector types and naming conventions, so AVX, SSE, and AVX2 modules can compose in user code.
- Immediate-bearing functions integrate with the compiler through `rustc_args_required_const`, forcing users to pass compile-time constants where LLVM or the ISA require them.
- The `extern "C"` builtin declarations integrate with LLVM lowering rather than with external system libraries; correctness therefore depends on compiler support for the linked intrinsic names.
- The embedded test module integrates with the `stdarch_test` harness, which provides feature detection and vector equality assertions such as `assert_eq_m256i`.

## Risks

- Unsafe API surface: every public intrinsic is `unsafe`, and many functions accept raw pointers for gathers or mask loads/stores. Misaligned, invalid, or out-of-bounds addresses remain the caller’s responsibility.
- Target-feature coupling: calling these functions without AVX2 support is invalid. The `#[target_feature(enable = "avx2")]` annotations protect codegen assumptions but do not eliminate misuse at integration boundaries.
- Backend sensitivity: the module relies heavily on LLVM intrinsic names and on LLVM recognizing specific shuffle/extract idioms. Compiler backend changes could affect instruction selection or behavior.
- Immediate handling complexity: functions that emulate AVX2 immediate semantics through nested macro-generated `match` trees are more error-prone than the thin wrapper cases. `_mm256_alignr_epi8`, `_mm256_shuffle_epi32`, and the various permute/shuffle helpers are the highest-maintenance parts of the file.
- Signed edge cases: operations like absolute value on `i8::MIN`, `i16::MIN`, and `i32::MIN` intentionally preserve hardware wraparound semantics rather than mathematical absolute values; this is correct for the intrinsic contract but easy for users to misunderstand.
- Gather and mask operations: the gather family has the densest pointer, mask, scale, and lane-shape combinations in the file, so it is a likely area for regressions if types or builtin signatures drift.

## Test and Build Signals

Build and configuration signals:

- Every intrinsic implementation is guarded by `#[target_feature(enable = "avx2")]`.
- Many APIs that need compile-time immediates are marked with `#[rustc_args_required_const(...)]`, which is a strong signal that build-time validation is part of the contract.
- Nearly all exported functions are marked `#[stable(feature = "simd_x86", since = "1.27.0")]`, indicating long-lived public API status.

Test signals:

- Many wrappers include `#[cfg_attr(test, assert_instr(...))]`, checking that test builds lower to the intended AVX2 mnemonic such as `vpabsd`, `vpgatherdd`, `vpermps`, or `vpshufb`.
- The file ends with a large `#[cfg(test)] mod tests` section containing 188 AVX2-gated tests using `#[simd_test(enable = "avx2")]`.
- The tests validate semantic behavior rather than only instruction selection; examples include wraparound absolute-value edge cases, arithmetic lane results, shuffle/permutation outcomes, and memory-oriented mask/gather behavior.

Taken together, the file has strong local validation signals for both code generation and functional semantics, especially compared with a typical thin intrinsic wrapper module.

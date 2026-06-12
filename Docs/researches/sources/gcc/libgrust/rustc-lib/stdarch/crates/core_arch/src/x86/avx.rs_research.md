# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/x86/avx.rs

## Purpose

This file implements the AVX-facing portion of Rust `stdarch` for x86/x86_64, exposing stable intrinsic-style APIs such as `_mm256_add_pd`, `_mm256_loadu_ps`, `_mm256_cmp_ps`, `_mm256_setr_epi32`, and related 128-bit AVX-encoded helpers. Its role is to provide Rust-callable wrappers around AVX instructions and LLVM AVX intrinsics while preserving Intel intrinsic naming, lane semantics, and immediate-operand behavior.

The module is not a compiler backend by itself. It is an API surface layer that maps Rust SIMD vector types and helper intrinsics onto AVX operations, with embedded tests and `assert_instr` annotations to validate intended code generation.

## Important APIs/Data Structures

Primary data types are imported from `crate::core_arch::x86::*` and include `__m256`, `__m256d`, `__m256i`, plus 128-bit siblings `__m128`, `__m128d`, and `__m128i`. Internally, wrappers frequently reinterpret these values as lane-typed vectors such as `u32x8`, `u64x4`, `i32x8`, `i64x4`, `i8x32`, and `i16x16` from `core_arch::simd::*`.

The exported API surface is broad but falls into recurring families:

- Arithmetic and logical wrappers: `_mm256_add_*`, `_mm256_sub_*`, `_mm256_mul_*`, `_mm256_div_*`, `_mm256_and_*`, `_mm256_or_*`, `_mm256_xor_*`, `_mm256_andnot_*`, `_mm256_max_*`, `_mm256_min_*`.
- Shuffle, blend, and permutation APIs: `_mm256_shuffle_*`, `_mm256_blend_*`, `_mm256_blendv_*`, `_mm256_permute*`, `_mm256_unpack*`, `_mm256_insertf128_*`, `_mm256_extractf128_*`.
- Comparison and test APIs: `_mm*_cmp_*`, comparison-mode constants `_CMP_*`, `_mm256_test*`, `_mm_test*`, `_mm256_movemask_*`.
- Conversion and cast APIs: `_mm256_cvt*`, `_mm256_cvtt*`, `_mm256_cast*`, `_mm256_zext*`, `_mm256_cvtss_f32`.
- Memory access APIs: aligned/unaligned load-store routines, mask load/store, two-lane load/store helpers, non-temporal stores, and `lddqu`.
- Construction and state-management APIs: `_mm256_set*`, `_mm256_setr*`, `_mm256_setzero*`, `_mm256_undefined*`, `_mm256_zeroall`, `_mm256_zeroupper`.

Implementation helpers and contracts include:

- `#[target_feature(enable = "...")]` to gate each intrinsic on AVX or mixed AVX/SSE availability.
- `#[rustc_args_required_const(...)]` plus `constify_imm8!`, `constify_imm6!`, `constify_imm5!`, and `constify_imm4!` to force immediate operands into compile-time constants.
- `simd_*` operations such as `simd_add`, `simd_mul`, `simd_shuffle4`, `simd_shuffle8`, `simd_extract`, `simd_insert`, `simd_cast`, `simd_and`, `simd_or`, and `simd_xor`.
- `transmute` for zero-cost bit reinterpretation between public SIMD wrapper types and internal lane vectors.
- An `extern "C"` block that binds directly to LLVM intrinsics like `llvm.x86.avx.addsub.pd.256`, `llvm.x86.avx.vperm2f128.ps.256`, `llvm.x86.avx.maskload.ps.256`, and `llvm.x86.avx.vtestz.pd.256`.

## Control Flow

Control flow is almost entirely straight-line and data-parallel. Most functions are thin wrappers with one of four patterns:

1. Direct generic SIMD operation.
   Functions such as `_mm256_add_ps`, `_mm256_mul_pd`, `_mm256_div_ps`, and `_mm256_min_pd` immediately call `simd_add`, `simd_mul`, `simd_div`, or `simd_fmin`.

2. Bit reinterpretation followed by integer-lane logic.
   Floating-point bitwise ops like `_mm256_and_pd`, `_mm256_or_ps`, and `_mm256_xor_pd` transmute float vectors into unsigned lane vectors, apply `simd_and`/`simd_or`/`simd_xor`, then transmute back.

3. Immediate-driven branch expansion through macros.
   Shuffle, blend, compare, extract/insert, and round APIs normalize an `imm8` value, then route through nested macros or `constify_*` expansion. `_mm256_shuffle_ps`, `_mm256_blend_pd`, `_mm256_permute_pd`, and `_mm256_cmp_ps` are representative. This keeps the public API Intel-compatible while ensuring LLVM sees immediate constants.

4. Delegation to LLVM AVX intrinsics or specialized helpers.
   Functions such as `_mm256_addsub_ps`, `_mm256_blendv_pd`, `_mm256_dp_ps`, `_mm256_maskstore_ps`, `_mm256_lddqu_si256`, `_mm256_testz_pd`, `_mm256_rcp_ps`, and `_mm256_zeroall` route through explicitly linked LLVM intrinsics or lower-level crate helpers.

The memory APIs have a few distinct control-flow choices:

- Aligned loads/stores use direct pointer dereference and therefore rely on caller alignment guarantees.
- Unaligned loads allocate a temporary destination with `_mm256_undefined_*` and fill it via `ptr::copy_nonoverlapping`.
- Unaligned stores and some specialized stores defer to LLVM-linked helpers like `storeupd256`, `storeups256`, or `storeudq256`.
- Masked load/store calls pass raw byte pointers and integer masks into AVX mask intrinsics.

The cast family splits into semantic categories:

- Pure reinterpret casts use `transmute` and are intended to generate no instructions.
- Narrowing casts from 256-bit to 128-bit use `simd_shuffle*` to select low lanes.
- Widening casts from 128-bit to 256-bit emulate “upper bits undefined” behavior with placeholder duplicated lanes; separate `_mm256_zext*` functions are provided when the upper half must be zeroed.

The bottom-of-file test module is a large battery of `#[simd_test(enable = "avx")]` functions. Each test constructs vectors, invokes a wrapper, and compares against expected values with `assert_eq_m256*` helpers. This is the main behavioral validation path present in the file.

## Dependencies

Direct crate dependencies visible in the file are:

- `crate::core_arch::simd::*` for vector lane types and generic SIMD operations.
- `crate::core_arch::simd_llvm::*` for helper macros and possibly additional LLVM-backed support routines.
- `crate::core_arch::x86::*` for public x86 SIMD wrapper types and adjacent helper intrinsics.
- `crate::intrinsics` for `nontemporal_store`.
- `crate::mem::{self, transmute}` and `crate::ptr` for unsafe memory manipulation and representation changes.

Test-only dependencies are:

- `stdarch_test::assert_instr` to assert expected emitted instructions in unit tests.
- `stdarch_test::simd_test` to run tests only when AVX is available.
- `crate::hint::black_box` to inhibit optimizer elision in some tests.

Backend/compiler dependencies are explicit through the `extern "C"` LLVM bindings. The module expects LLVM to provide AVX-specific symbols for arithmetic combinations, compare forms, permutes, broadcasts, masked memory operations, reciprocal approximations, ptest/vtest variants, and register-state management instructions.

## Integration Points

This module integrates upward as part of the `stdarch` x86 intrinsic surface. Other Rust code can import these functions through the x86 intrinsic modules and rely on their Intel-style names and signatures. It also integrates laterally with sibling SSE/SSE2 functionality: several AVX wrappers call 128-bit helpers such as `_mm_setzero_ps`, `_mm_setzero_pd`, `_mm_loadu_ps`, `_mm_loadu_pd`, and `_mm_loadu_si128`, and some functions require mixed target features like `"avx,sse"` or `"avx,sse2"`.

On the backend side, integration is split between:

- Generic Rust SIMD operations that the compiler lowers.
- Named LLVM AVX intrinsics in the `extern "C"` block.
- Instruction-shape assertions in tests through `assert_instr`.

The file also defines stable compare predicate constants `_CMP_*`, which form an integration contract with all compare APIs that accept immediate predicates.

## Risks

The main risk surface is unsafe ABI- and codegen-sensitive behavior. All APIs are `unsafe`, many assume correct alignment, valid pointers, correct target feature availability, and correct interpretation of “undefined” upper lanes. Misuse can cause undefined behavior or hardware faults, especially in aligned load/store routines.

Several implementation comments identify known codegen mismatches or compromises:

- Multiple `assert_instr` annotations intentionally assert a different mnemonic than the documented ideal, for example `vandps` instead of `vandpd`, `vorps` instead of `vorpd`, `vxorps` instead of `vxorpd`, `vmovaps` instead of `vmovapd`/`vmovdqa`, and `vmovups` instead of `vmovupd`/`vmovdqu`.
- `_mm256_castps128_ps256`, `_mm256_castpd128_pd256`, and `_mm256_castsi128_si256` use shuffles that duplicate low-lane values because true “undefined upper bits” are not directly expressed; comments mark these as `FIXME`.
- `_mm256_undefined_ps` and `_mm256_undefined_pd` return zero-filled vectors, not truly undefined values, and `_mm256_undefined_si256` explicitly uses `MaybeUninit::assume_init()` with a comment that the signature should ideally expose `MaybeUninit`.
- Some wrappers state that the intrinsic has no corresponding hardware instruction and are implemented compositionally, so exact instruction selection may vary by optimizer/backend behavior.

Another risk is maintainability: the file is large and repetitive, with many manually encoded shuffle tables and immediate-decoding branches. A subtle lane index mistake would produce semantically valid but incorrect vector behavior that may only surface under specific inputs.

## Test/Build Signals

The file includes strong local verification signals:

- Nearly every API has an adjacent `#[cfg_attr(test, assert_instr(...))]` annotation documenting intended instruction selection.
- A large `#[cfg(test)] mod tests` section exercises arithmetic, logic, shuffles, blends, conversions, loads/stores, casts, zero-extension, lane composition, streaming stores, and scalar extraction under `#[simd_test(enable = "avx")]`.
- The tests use typed equality helpers like `assert_eq_m256`, `assert_eq_m256d`, `assert_eq_m256i`, `assert_eq_m128`, and `assert_eq_m128d`, which indicates the expected lane-by-lane semantics are checked directly.

The same test/build signals also expose caution points:

- Several `FIXME` comments next to `assert_instr` annotations show that instruction-selection validation is known to be imperfect in some cases.
- The module’s reliance on `#[target_feature]` and `simd_test(enable = "avx")` implies build/test success depends on toolchain support for AVX lowering and on running tests in an AVX-capable environment.
- Because many APIs lower through LLVM intrinsic names, backend regressions in LLVM or Rust codegen would be integration-sensitive even if the Rust source remains unchanged.

# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/x86/avx512f.rs

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_56e5783fb887_0001: lines 1-5144
- chunk_b49937d776ad_0002: lines 5145-11356
- chunk_5be399b05045_0003: lines 11357-18271
- chunk_82bb61202821_0004: lines 18272-20921

## Synthesized Findings

### chunk_56e5783fb887_0001 lines 1-5144

# Chunk Research: chunk_56e5783fb887_0001

Source path: `sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/x86/avx512f.rs`  
Line range: 1-5144

## Scope

This chunk opens the AVX-512F x86 intrinsic module and defines the first large block of public Rust wrappers for 512-bit SIMD operations. It covers imports, test-only instruction assertions, arithmetic/min/max/sqrt/fused-multiply-add families, approximate reciprocal and reciprocal-square-root families, exponent and mantissa extraction, embedded-rounding and SAE variants, and the first float-to-integer conversion wrappers.

The chunk ends at documentation for `_mm512_mask_cvtps_epu32`; that function body starts after line 5144 and must be handled by the next chunk. Several helpers invoked here are also defined outside this chunk, including zero/set/and constructors later in the same file, LLVM extern bindings near the file tail, enum constants, and macro definitions in the x86 macro module.

## Public API Surface

All public functions in this chunk are `#[inline]`, `#[target_feature(enable = "avx512f")]`, and `pub unsafe fn`. Test builds attach `#[cfg_attr(test, assert_instr(...))]` to assert expected instruction lowering.

Core integer and floating arithmetic families:

- Absolute value: `_mm512_abs_epi32`, `_mm512_mask_abs_epi32`, `_mm512_maskz_abs_epi32`, `_mm512_abs_epi64`, `_mm512_mask_abs_epi64`, `_mm512_maskz_abs_epi64`, plus floating `_mm512_abs_ps`, `_mm512_mask_abs_ps`, `_mm512_abs_pd`, `_mm512_mask_abs_pd`.
- Add/subtract/multiply/divide: `_mm512_add_*`, `_mm512_sub_*`, `_mm512_mul_*`, `_mm512_div_*` for `epi32`, `epi64`, `ps`, and `pd` where AVX-512F supports them. Most families include writemask and zeromask variants.
- Integer multiply variants: `_mm512_mul_epi32`, `_mm512_mullo_epi32`, `_mm512_mullox_epi64`, `_mm512_mul_epu32`, with mask/maskz forms where present.
- Min/max: signed and unsigned integer min/max for 32-bit and 64-bit lanes plus `ps`/`pd` float min/max, again with mask/maskz wrappers.
- Square root: `_mm512_sqrt_ps`, `_mm512_sqrt_pd`, and mask/maskz variants.

Fused floating-point families:

- Basic fused multiply/add/subtract: `_mm512_fmadd_{ps,pd}`, `_mm512_fmsub_{ps,pd}`, `_mm512_fnmadd_{ps,pd}`, `_mm512_fnmsub_{ps,pd}`.
- Alternating add/subtract forms: `_mm512_fmaddsub_{ps,pd}` and `_mm512_fmsubadd_{ps,pd}`.
- Each fused family has mask, maskz, and mask3 variants. Mask variants copy unselected lanes from the first arithmetic operand; mask3 variants copy from `c`; maskz variants zero unselected lanes.

Approximation and decomposition APIs:

- Approximate reciprocal and reciprocal square root: `_mm512_rcp14_{ps,pd}` and `_mm512_rsqrt14_{ps,pd}`, with mask/maskz forms.
- Exponent extraction: `_mm512_getexp_{ps,pd}` and mask/maskz forms.
- Mantissa normalization: `_mm512_getmant_{ps,pd}` and mask/maskz forms using `_MM_MANTISSA_NORM_ENUM` and `_MM_MANTISSA_SIGN_ENUM`.

Embedded rounding / SAE APIs:

- Rounding forms of add/sub/mul/div/sqrt and all fused multiply-add/sub families, named `_mm512_*_round_{ps,pd}`.
- SAE forms of min/max/getexp/getmant, named `_mm512_*_round_{ps,pd}` where the immediate argument is `sae`.
- These functions use `#[rustc_args_required_const(...)]` for immediate control operands and dispatch through local `macro_rules! call` closures plus `constify_imm4_round!`, `constify_imm4_sae!`, `constify_imm4_mantissas!`, or `constify_imm4_mantissas_sae!`.

Conversion APIs at the chunk end:

- `_mm512_cvtps_epi32`, `_mm512_mask_cvtps_epi32`, and `_mm512_maskz_cvtps_epi32` convert `__m512` float lanes to signed 32-bit integer lanes through `vcvtps2dq`.
- `_mm512_cvtps_epu32` converts `__m512` float lanes to unsigned 32-bit integer lanes through `vcvtps2udq`.
- The doc comment for `_mm512_mask_cvtps_epu32` begins at lines 5142-5144 but the signature/body are outside this chunk.

## Control Flow and Implementation Patterns

The module is intentionally flat: each intrinsic wrapper directly computes a result and returns it, with no persistent state and no complex branching. Control flow mostly consists of:

- Reinterpreting Rust SIMD wrapper types with `.as_i32x16()`, `.as_i64x8()`, `.as_u32x16()`, `.as_f32x16()`, or `.as_f64x8()`.
- Calling generic SIMD operators such as `simd_add`, `simd_sub`, `simd_mul`, `simd_div`, `simd_gt`, `simd_lt`, `simd_ge`, `simd_le`, `simd_select`, and `simd_select_bitmask`.
- Calling LLVM-backed AVX-512 intrinsics such as `vaddps`, `vaddpd`, `vdivps`, `vdivpd`, `vsqrtps`, `vsqrtpd`, `vfmadd132ps`, `vfmadd132pd`, `vfmaddsub213ps`, `vfmaddsub213pd`, `vrcp14ps`, `vrsqrt14pd`, `vgetexpps`, `vgetmantpd`, `vcvtps2dq`, and `vcvtps2udq`.
- Constructing zero vectors either with `mem::zeroed()` for raw vector types or `_mm512_setzero_*()` helpers.
- Returning through `transmute` to convert between architecture wrapper types and raw SIMD vector representations.

Masking follows a consistent convention:

- Full-mask wrappers pass literal masks such as `0b11111111_11111111` for 16-lane `ps`/i32 operations and `0b11111111` for 8-lane `pd`/i64 operations.
- Writemask wrappers either call a lower-level masked intrinsic with `src` as the passthrough operand or compute an unmasked result and merge with `simd_select_bitmask(k, computed, src)`.
- Zeromask wrappers use a zero vector as passthrough or select fallback.
- Mask widths align with lane counts: `__mmask16` for 16 x 32-bit lanes and `__mmask8` for 8 x 64-bit lanes.

Some hardware operations are synthesized:

- Integer absolute value computes `zero - a`, compares `a > 0`, then selects positive lanes from `a` and negative lanes from the subtraction.
- Floating absolute value clears the sign bit by constructing an integer all-lanes mask (`0x7fffffff` or `0x7fffffffffffffff`) and applying `_mm512_and_epi32` or `_mm512_and_epi64`.
- Fused subtract and negated fused operations are expressed through add-style FMA intrinsics by negating `a` and/or `c` with `simd_sub(zero, operand)`.

## State and Data Model

This chunk has no module-level mutable state. All state is per-call local:

- Input and output vector wrapper types are `__m512`, `__m512d`, and `__m512i`.
- Masks are value parameters of type `__mmask16` or `__mmask8`.
- Immediate control values for rounding, SAE, mantissa interval, and mantissa sign are function parameters constrained at compile time by `#[rustc_args_required_const]`.
- Temporary zero vectors are created as raw SIMD vector types or via zero constructors.
- Temporary results are generally kept as raw lane vectors before final `transmute`.

The chunk relies on Rust type-level lane width discipline rather than runtime validation. Passing a mask wider than the lane count is naturally truncated by the `__mmask8`/`__mmask16` type expected by each intrinsic.

## Dependencies

Imports at the top pull in:

- `crate::core_arch::simd::*` for portable SIMD vector types and operations.
- `crate::core_arch::simd_llvm::*` for LLVM intrinsic bindings used by wrappers.
- `crate::core_arch::x86::*` for x86/x86_64 SIMD wrapper types, constants, and helper intrinsics.
- `crate::mem::{self, transmute}` and `crate::ptr`; `ptr` is imported here but not visibly used in this line range.
- `stdarch_test::assert_instr` under `#[cfg(test)]`.

Important cross-file or later-file dependencies visible from this chunk:

- `constify_imm4_round!`, `constify_imm4_sae!`, `constify_imm4_mantissas!`, and `constify_imm4_mantissas_sae!` are macro definitions outside this file chunk, in the x86 macro support.
- Rounding constants such as `_MM_FROUND_CUR_DIRECTION` and enum aliases such as `_MM_MANTISSA_NORM_ENUM` and `_MM_MANTISSA_SIGN_ENUM` are not defined in this chunk.
- Helper intrinsics called before their definitions include `_mm512_setzero_ps`, `_mm512_setzero_pd`, `_mm512_setzero_si512`, `_mm512_set1_epi32`, `_mm512_set1_epi64`, `_mm512_and_epi32`, and `_mm512_and_epi64`; they appear later in the same source file.
- LLVM extern declarations for many `v*` functions are near the bottom of `avx512f.rs`, outside this chunk.

## Risks and Edge Cases

Correctness risks are mainly semantic drift between Rust wrappers, LLVM lowering, and Intel intrinsic contracts:

- The FMA family intentionally maps several subtract/negative variants through `vfmadd*` intrinsics plus explicit negation. This depends on LLVM preserving fused semantics and instruction selection comments already note that clang/GCC may emit different mnemonic variants.
- Floating min/max semantics around NaN, signed zero, and exception suppression are delegated to LLVM/native instructions; wrappers do not add Rust-side special-case handling.
- Rounding and SAE immediates are compile-time constrained, but invalid constant values still depend on the `constify_*` macros for acceptance/rejection behavior.
- `mem::zeroed()` is used for raw SIMD vector types; comments explicitly assert that all-zero is valid for integer vectors, and the same pattern is used for float vectors in fused negation code.
- Numerous functions use `transmute`, so ABI/layout assumptions for `__m512`, `__m512d`, `__m512i`, and raw SIMD vector types must remain consistent with the rest of `core_arch`.
- Some assert-instruction annotations use broad mnemonics such as `vfmadd` for multiple possible encoded instruction forms; tests may tolerate mnemonic aliases rather than one exact source-level operation.
- The import of `ptr` is unused within this chunk and may only be needed by later code in the same module.

## Unresolved Cross-Chunk References

- `_mm512_mask_cvtps_epu32` starts immediately after this chunk; only its documentation header is visible at lines 5142-5144.
- Follow-on conversion, rounding conversion, load/store, compare, set, bitwise, constants, extern declarations, and tests are outside this chunk.
- The helper functions used by early wrappers but defined later in the same file need correlation in later chunk reports to fully resolve call targets.
- The test module for `assert_instr` coverage is outside this chunk, so this report cannot confirm runtime/unit coverage for the wrappers listed here.


### chunk_b49937d776ad_0002 lines 5145-11356

# Chunk Research: chunk_b49937d776ad_0002

Source path: `sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/x86/avx512f.rs`

Line range: 5145-11356

## Scope

This chunk is a large middle section of the AVX-512F x86 intrinsic wrapper file in Rust `core_arch`. It exposes many public `#[target_feature(enable = "avx512f")]` `unsafe fn` wrappers for Intel-style `_mm512_*` intrinsics. Most functions are thin translations from Rust newtype vector arguments (`__m512`, `__m512d`, `__m512i`, `__m256`, `__m256d`, `__m256i`, `__m128`, `__m128d`, `__m128i`) into internal SIMD vector types, call LLVM/platform intrinsic declarations or `simd_shuffle*`/`simd_select_bitmask`, then `transmute` back into the public vector type.

The chunk starts in the middle of the single-precision-to-unsigned-integer conversion family and ends in the middle of the `f64x4` broadcast family. It is not a complete semantic unit by itself; neighboring chunks define preceding conversion wrappers and following broadcast/blend/logic wrappers.

## API Surface

### Float/integer conversion wrappers

Lines 5145-5872 cover conversion intrinsics:

- `_mm512_mask_cvtps_epu32`, `_mm512_maskz_cvtps_epu32`.
- `_mm512_cvtps_pd`, `_mm512_mask_cvtps_pd`, `_mm512_maskz_cvtps_pd`.
- Rounding-controlled `_mm512_cvt_roundps_epi32`, `_mm512_mask_cvt_roundps_epi32`, `_mm512_maskz_cvt_roundps_epi32`.
- Rounding-controlled unsigned variants `_mm512_cvt_roundps_epu32`, `_mm512_mask_cvt_roundps_epu32`, `_mm512_maskz_cvt_roundps_epu32`.
- SAE-controlled `_mm512_cvt_roundps_pd`, `_mm512_mask_cvt_roundps_pd`, `_mm512_maskz_cvt_roundps_pd`.
- Truncating conversion with SAE: `_mm512_cvtt_roundps_epi32`, `_mm512_mask_cvtt_roundps_epi32`, `_mm512_maskz_cvtt_roundps_epi32`, `_mm512_cvtt_roundps_epu32`, `_mm512_mask_cvtt_roundps_epu32`, `_mm512_maskz_cvtt_roundps_epu32`, `_mm512_cvtt_roundpd_epi32`, `_mm512_mask_cvtt_roundpd_epi32`, `_mm512_maskz_cvtt_roundpd_epi32`, `_mm512_cvtt_roundpd_epu32`, `_mm512_mask_cvtt_roundpd_epu32`, `_mm512_maskz_cvtt_roundpd_epu32`.
- Non-rounding truncating aliases using current direction defaults: `_mm512_cvttps_epi32`, `_mm512_mask_cvttps_epi32`, `_mm512_maskz_cvttps_epi32`, `_mm512_cvttps_epu32`, `_mm512_mask_cvttps_epu32`, `_mm512_maskz_cvttps_epu32`, `_mm512_cvttpd_epi32`, `_mm512_mask_cvttpd_epi32`, `_mm512_maskz_cvttpd_epi32`, `_mm512_cvttpd_epu32`, `_mm512_mask_cvttpd_epu32`, `_mm512_maskz_cvttpd_epu32`.

These wrappers rely on LLVM intrinsics such as `vcvtps2dq`, `vcvtps2udq`, `vcvtps2pd`, `vcvttps2dq`, `vcvttps2udq`, `vcvttpd2dq`, and `vcvttpd2udq` declared later in the same file. Writemask variants pass `src` as the merge vector. Zero-mask variants pass an all-zero vector from `_mm512_setzero_*` or `_mm256_setzero_*`.

### Zero and set helpers

Lines 5887-5918 provide:

- `_mm512_setzero_pd`, `_mm512_setzero_ps`, `_mm512_setzero_si512`.
- `_mm512_setr_epi32`, which constructs an `__m512i` from 16 `i32` values in row order.

The zero helpers use `mem::zeroed()` for vector newtypes. This is a shared dependency for many maskz functions later in the chunk.

### Gather and scatter wrappers

Lines 5949-6683 expose AVX-512 gather/scatter wrappers over raw byte pointers:

- Floating gather: `_mm512_i32gather_pd`, `_mm512_mask_i32gather_pd`, `_mm512_i64gather_pd`, `_mm512_mask_i64gather_pd`, `_mm512_i64gather_ps`, `_mm512_mask_i64gather_ps`, `_mm512_i32gather_ps`, `_mm512_mask_i32gather_ps`.
- Integer gather: `_mm512_i32gather_epi32`, `_mm512_mask_i32gather_epi32`, `_mm512_i32gather_epi64`, `_mm512_mask_i32gather_epi64`, `_mm512_i64gather_epi64`, `_mm512_mask_i64gather_epi64`, `_mm512_i64gather_epi32`, `_mm512_mask_i64gather_epi32`.
- Floating scatter: `_mm512_i32scatter_pd`, `_mm512_mask_i32scatter_pd`, `_mm512_i64scatter_pd`, `_mm512_mask_i64scatter_pd`, `_mm512_i32scatter_ps`, `_mm512_mask_i32scatter_ps`, `_mm512_i64scatter_ps`, `_mm512_mask_i64scatter_ps`.
- Integer scatter: `_mm512_i32scatter_epi64`, `_mm512_mask_i32scatter_epi64`, `_mm512_i64scatter_epi64`, `_mm512_mask_i64scatter_epi64`, `_mm512_i32scatter_epi32`, `_mm512_mask_i32scatter_epi32`, `_mm512_i64scatter_epi32`, `_mm512_mask_i64scatter_epi32`.

All gather/scatter functions take `slice: *const u8` or `slice: *mut u8` and cast it to `*const i8` or `*mut i8` before calling the corresponding external intrinsic. The `scale` argument is marked const via `#[rustc_args_required_const(...)]` and dispatched through `constify_imm8_gather!` in most wrappers. One masked `i32gather_epi32` path uses `constify_imm8!` instead of `constify_imm8_gather!`, which is worth preserving or reviewing against the intended scale restrictions.

### Rotates, shifts, and variable shifts

Lines 6693-7798 expose rotate and shift families:

- Immediate rotates: `_mm512_rol_epi32`, `_mm512_mask_rol_epi32`, `_mm512_maskz_rol_epi32`, `_mm512_ror_epi32`, `_mm512_mask_ror_epi32`, `_mm512_maskz_ror_epi32`, plus 64-bit variants.
- Immediate logical shifts: `_mm512_slli_epi32`, `_mm512_mask_slli_epi32`, `_mm512_maskz_slli_epi32`, `_mm512_srli_epi32`, `_mm512_mask_srli_epi32`, `_mm512_maskz_srli_epi32`, plus 64-bit variants.
- Scalar-count vector shifts: `_mm512_sll_epi32`, `_mm512_mask_sll_epi32`, `_mm512_maskz_sll_epi32`, `_mm512_srl_epi32`, `_mm512_mask_srl_epi32`, `_mm512_maskz_srl_epi32`, `_mm512_sll_epi64`, `_mm512_mask_sll_epi64`, `_mm512_maskz_sll_epi64`, `_mm512_srl_epi64`, `_mm512_mask_srl_epi64`, `_mm512_maskz_srl_epi64`, `_mm512_sra_epi32`, `_mm512_mask_sra_epi32`, `_mm512_maskz_sra_epi32`, `_mm512_sra_epi64`, `_mm512_mask_sra_epi64`, `_mm512_maskz_sra_epi64`.
- Immediate arithmetic shifts: `_mm512_srai_epi32`, `_mm512_mask_srai_epi32`, `_mm512_maskz_srai_epi32`, `_mm512_srai_epi64`, `_mm512_mask_srai_epi64`, `_mm512_maskz_srai_epi64`.
- Per-lane variable arithmetic shifts and rotates: `_mm512_srav_epi32`, `_mm512_mask_srav_epi32`, `_mm512_maskz_srav_epi32`, `_mm512_srav_epi64`, `_mm512_mask_srav_epi64`, `_mm512_maskz_srav_epi64`, `_mm512_rolv_epi32`, `_mm512_mask_rolv_epi32`, `_mm512_maskz_rolv_epi32`, `_mm512_rorv_epi32`, `_mm512_mask_rorv_epi32`, `_mm512_maskz_rorv_epi32`, `_mm512_rolv_epi64`, `_mm512_mask_rolv_epi64`, `_mm512_maskz_rolv_epi64`, `_mm512_rorv_epi64`, `_mm512_mask_rorv_epi64`, `_mm512_maskz_rorv_epi64`.
- Variable logical shifts: `_mm512_sllv_epi32`, `_mm512_mask_sllv_epi32`, `_mm512_maskz_sllv_epi32`, `_mm512_srlv_epi32`, `_mm512_mask_srlv_epi32`, `_mm512_maskz_srlv_epi32`, `_mm512_sllv_epi64`, `_mm512_mask_sllv_epi64`, `_mm512_maskz_sllv_epi64`, `_mm512_srlv_epi64`, `_mm512_mask_srlv_epi64`, `_mm512_maskz_srlv_epi64`.

Immediate variants use small local `macro_rules! call` blocks and `constify_imm8_sae!`. Scalar-count and variable-count variants call declared LLVM intrinsics directly and merge with `simd_select_bitmask` for masks.

### Permutes and permutex variants

Lines 7811-8499 implement permute families:

- Immediate lane permutes: `_mm512_permute_ps`, `_mm512_mask_permute_ps`, `_mm512_maskz_permute_ps`, `_mm512_permute_pd`, `_mm512_mask_permute_pd`, `_mm512_maskz_permute_pd`, `_mm512_permutex_epi64`, `_mm512_mask_permutex_epi64`, `_mm512_maskz_permutex_epi64`, `_mm512_permutex_pd`, `_mm512_mask_permutex_pd`, `_mm512_maskz_permutex_pd`.
- Variable index permutes: `_mm512_permutevar_epi32`, `_mm512_mask_permutevar_epi32`, `_mm512_permutevar_ps`, `_mm512_mask_permutevar_ps`, `_mm512_maskz_permutevar_ps`, `_mm512_permutevar_pd`, `_mm512_mask_permutevar_pd`, `_mm512_maskz_permutevar_pd`.
- Full-width permutex variants: `_mm512_permutexvar_epi32`, `_mm512_mask_permutexvar_epi32`, `_mm512_maskz_permutexvar_epi32`, `_mm512_permutexvar_epi64`, `_mm512_mask_permutexvar_epi64`, `_mm512_maskz_permutexvar_epi64`, `_mm512_permutexvar_ps`, `_mm512_mask_permutexvar_ps`, `_mm512_maskz_permutexvar_ps`, `_mm512_permutexvar_pd`, `_mm512_mask_permutexvar_pd`, `_mm512_maskz_permutexvar_pd`.
- Two-source permutex variants: `_mm512_permutex2var_epi32`, `_mm512_mask_permutex2var_epi32`, `_mm512_maskz_permutex2var_epi32`, `_mm512_mask2_permutex2var_epi32`, plus epi64, ps, and pd variants.

The immediate forms call `vpermilps`, `vpermilpd`, `vpermq`, and similar declarations through `constify_imm8_sae!`. Variable forms call `vpermd`, `vpermq`, `vpermps`, `vpermpd`, `vpermi2d`, `vpermi2q`, `vpermi2ps`, and `vpermi2pd`.

### Manual shuffle expansions

Lines 8517-10136 implement many shuffle APIs by expanding immediate values into explicit `simd_shuffle16` or `simd_shuffle8` masks:

- `_mm512_shuffle_epi32`, `_mm512_mask_shuffle_epi32`, `_mm512_maskz_shuffle_epi32`.
- `_mm512_shuffle_ps`, `_mm512_mask_shuffle_ps`, `_mm512_maskz_shuffle_ps`.
- `_mm512_shuffle_pd`, `_mm512_mask_shuffle_pd`, `_mm512_maskz_shuffle_pd`.
- Cross-128-bit lane shuffles: `_mm512_shuffle_i32x4`, `_mm512_mask_shuffle_i32x4`, `_mm512_maskz_shuffle_i32x4`, `_mm512_shuffle_i64x2`, `_mm512_mask_shuffle_i64x2`, `_mm512_maskz_shuffle_i64x2`, `_mm512_shuffle_f32x4`, `_mm512_mask_shuffle_f32x4`, `_mm512_maskz_shuffle_f32x4`, `_mm512_shuffle_f64x2`, `_mm512_mask_shuffle_f64x2`, `_mm512_maskz_shuffle_f64x2`.
- `_mm512_extractf32x4_ps`.

These functions are more complex than most of the chunk. They assert immediate bounds (`0..=255` or `0..=3` depending on the operation), mask the immediate to `u8`, then use nested local macros and `match` arms to materialize a compile-time shuffle mask. Masked variants compute the full shuffle, then choose between shuffled lanes and `src` or zero.

### Duplicate, insert, unpack, cast, and broadcast wrappers

Lines 10152-11356 cover:

- Duplicates: `_mm512_moveldup_ps`, `_mm512_mask_moveldup_ps`, `_mm512_maskz_moveldup_ps`, `_mm512_movehdup_ps`, `_mm512_mask_movehdup_ps`, `_mm512_maskz_movehdup_ps`, `_mm512_movedup_pd`, `_mm512_mask_movedup_pd`, `_mm512_maskz_movedup_pd`.
- Inserts: `_mm512_inserti32x4`, `_mm512_mask_inserti32x4`, `_mm512_maskz_inserti32x4`, `_mm512_inserti64x4`, `_mm512_mask_inserti64x4`, `_mm512_maskz_inserti64x4`, `_mm512_insertf32x4`, `_mm512_mask_insertf32x4`, `_mm512_maskz_insertf32x4`, `_mm512_insertf64x4`, `_mm512_mask_insertf64x4`, `_mm512_maskz_insertf64x4`.
- Unpacks: `_mm512_unpackhi_epi32`, `_mm512_mask_unpackhi_epi32`, `_mm512_maskz_unpackhi_epi32`, `_mm512_unpackhi_epi64`, `_mm512_mask_unpackhi_epi64`, `_mm512_maskz_unpackhi_epi64`, `_mm512_unpackhi_ps`, `_mm512_mask_unpackhi_ps`, `_mm512_maskz_unpackhi_ps`, `_mm512_unpackhi_pd`, `_mm512_mask_unpackhi_pd`, `_mm512_maskz_unpackhi_pd`, and corresponding `unpacklo` variants.
- Casts between 128/256/512-bit vector newtypes: `_mm512_castps128_ps512`, `_mm512_castps256_ps512`, `_mm512_castps512_ps128`, `_mm512_castps512_ps256`, `_mm512_castps_pd`, `_mm512_castps_si512`, `_mm512_castpd128_pd512`, `_mm512_castpd256_pd512`, `_mm512_castpd512_pd128`, `_mm512_castpd512_pd256`, `_mm512_castpd_ps`, `_mm512_castpd_si512`, `_mm512_castsi128_si512`, `_mm512_castsi256_si512`, `_mm512_castsi512_si128`, `_mm512_castsi512_si256`, `_mm512_castsi512_ps`, `_mm512_castsi512_pd`.
- Broadcasts: `_mm512_broadcastd_epi32`, `_mm512_mask_broadcastd_epi32`, `_mm512_maskz_broadcastd_epi32`, `_mm512_broadcastq_epi64`, `_mm512_mask_broadcastq_epi64`, `_mm512_maskz_broadcastq_epi64`, `_mm512_broadcastss_ps`, `_mm512_mask_broadcastss_ps`, `_mm512_maskz_broadcastss_ps`, `_mm512_broadcastsd_pd`, `_mm512_mask_broadcastsd_pd`, `_mm512_maskz_broadcastsd_pd`, `_mm512_broadcast_i32x4`, `_mm512_mask_broadcast_i32x4`, `_mm512_maskz_broadcast_i32x4`, `_mm512_broadcast_i64x4`, `_mm512_mask_broadcast_i64x4`, `_mm512_maskz_broadcast_i64x4`, `_mm512_broadcast_f32x4`, `_mm512_mask_broadcast_f32x4`, `_mm512_maskz_broadcast_f32x4`, `_mm512_broadcast_f64x4`.

The final API in range, `_mm512_broadcast_f64x4`, is only the unmasked base form. Its masked and zero-masked variants begin immediately after this chunk.

## Control Flow Patterns

Most functions are straight-line wrappers with one of these patterns:

- Convert input newtypes to lane vectors with `as_f32x16`, `as_f64x8`, `as_i32x16`, `as_i64x8`, `as_u32x16`, or narrower variants.
- Call a declared target intrinsic or a generic SIMD helper.
- For regular variants, `transmute` the result to the public vector newtype.
- For writemask variants, compute the operation result and return `simd_select_bitmask(k, result, src_lanes)`.
- For zeromask variants, compute the operation result and return `simd_select_bitmask(k, result, zero_lanes)`.

The non-trivial control flow is localized:

- Immediate-controlled wrappers use a local `macro_rules! call` plus `constify_imm*` macros. This forces the immediate into a compile-time constant accepted by the LLVM intrinsic.
- Hand-written shuffle functions use nested local macros plus `match` on immediate bit fields. The `match` structure encodes immediate decoding rather than runtime branching intended for final codegen.
- Insert/extract functions use `assert!` for immediate range validation, then `match imm8 & mask` to select a shuffle pattern.
- Gather/scatter wrappers use local macros for scale dispatch and make the actual memory operation in the macro expansion.

There are no loops, persistent data structures, or dynamic allocation in this chunk.

## State and Data Semantics

The chunk does not define mutable global state. State exists only as lane vectors in local variables:

- `src` values model the merge state for writemask variants.
- zero vectors from `_mm512_setzero_*` and `_mm256_setzero_*` model inactive lanes for maskz variants.
- `mask`/`k` values are `__mmask16` or `__mmask8` and are passed directly to `simd_select_bitmask` or cast to `i16`/`i8` for LLVM gather/scatter intrinsics.
- Gather wrappers use a zero vector and an all-ones mask (`-1`) for unmasked loads.
- Scatter wrappers use an all-ones mask (`-1`) for unmasked stores.
- Cast helpers that widen smaller vectors use `simd_shuffle*` with filler vectors from `_mm*_set1_*(-1)` or equivalent. Per the public API documentation in this chunk, the upper lanes are undefined; implementation fills them with a deterministic placeholder to satisfy Rust vector construction.

Because these functions are `unsafe` and `#[target_feature(enable = "avx512f")]`, callers must satisfy CPU feature requirements and pointer validity where raw memory access occurs.

## Dependencies

Visible dependencies in this chunk include:

- Public vector and mask types from `x86::mod.rs`: `__m512`, `__m512d`, `__m512i`, `__m256`, `__m256d`, `__m256i`, `__m128`, `__m128d`, `__m128i`, `__mmask16`, and `__mmask8`.
- Internal SIMD vector aliases such as `f32x16`, `f64x8`, `i32x16`, `i64x8`, `u32x16`, `i32x8`.
- Extension methods such as `as_f32x16`, `as_f64x8`, `as_i32x16`, `as_i64x8`, and related conversions.
- Generic SIMD helpers: `simd_shuffle2`, `simd_shuffle4`, `simd_shuffle8`, `simd_shuffle16`, `simd_select_bitmask`, and arithmetic/logical helpers where applicable.
- `transmute` and `mem::zeroed`.
- x86 constification macros from `core_arch/src/x86/macros.rs`: `constify_imm4_round!`, `constify_imm4_sae!`, `constify_imm8_gather!`, `constify_imm8!`, and `constify_imm8_sae!`.
- LLVM or platform intrinsic declarations later in this same source file, including conversion, gather/scatter, rotate, shift, permute, and compare/permute functions.
- Test-only `#[cfg_attr(test, assert_instr(...))]` annotations, which assert expected assembly mnemonics in stdarch tests. Several comments note expected Intel mnemonic mismatches where LLVM generates a related instruction.

## Risks and Edge Cases

- **Chunk boundary incompleteness:** The range begins after `_mm512_cvtps_epu32` and ends before `_mm512_mask_broadcast_f64x4`; full family-level reasoning requires adjacent chunks.
- **Raw pointer memory safety:** Gather/scatter APIs accept byte pointers and offsets with scale. The wrappers do not validate alignment, addressability, aliasing, or offset overflow. Safety is delegated to intrinsic semantics and caller obligations.
- **Scale immediate validation:** Gather/scatter scale dispatch depends on `constify_imm8_gather!` or, in one visible masked `i32gather_epi32` case, `constify_imm8!`. If these macros differ in accepted values, behavior or diagnostics can diverge across gather variants.
- **Immediate range assertions:** Some manual shuffle/insert/extract functions use runtime `assert!` despite also having `#[rustc_args_required_const]`. Invalid constants will panic in debug-like execution contexts before or during intrinsic lowering rather than being encoded.
- **Manual shuffle masks:** The nested macro shuffles are verbose and easy to misindex. A single index error would produce wrong lane selection while preserving types and often compiling cleanly.
- **Mask width correctness:** `__mmask16` must be used for 16-lane 32-bit/f32 operations, while `__mmask8` must be used for 8-lane 64-bit/f64 operations. The code generally follows this, but the density of wrappers increases copy/paste risk.
- **Type-punning with `transmute`:** Many functions rely on layout equivalence between public SIMD newtypes and internal lane vectors. This is normal for `core_arch` but tightly coupled to definitions in `x86::mod.rs`.
- **Rounding and SAE immediate semantics:** Conversion wrappers rely on `_MM_FROUND_*` constants and `constify_imm4_*` macros. Incorrect immediate filtering would change exception suppression or rounding behavior.
- **Instruction assertion drift:** Several comments indicate generated mnemonics differ from Intel's named instruction (`should be ...`). These are test/codegen expectations rather than functional semantics, but they are fragile across compiler backends.
- **Unsigned conversion source lane types:** Unsigned conversion wrappers sometimes use signed zero vectors as intrinsic source arguments where the declared intrinsic accepts signed lane vectors for unsigned results. This appears intentional in declarations such as `vcvttps2udq(a: f32x16, src: i32x16, ...) -> u32x16`, but should be preserved carefully.

## Unresolved Cross-Chunk References

- The preceding base conversion functions, including `_mm512_cvtps_epu32` and earlier `_mm512_cvtps_epi32` variants, are outside this range but are part of the same conversion families.
- `_MM_FROUND_CUR_DIRECTION`, `_MM_FROUND_NO_EXC`, and other rounding constants are referenced here but defined elsewhere in the file or module.
- The external intrinsic declarations used by this chunk are later in `avx512f.rs`, outside the requested line range.
- The constification macro definitions are outside this source file in `core_arch/src/x86/macros.rs`.
- Public vector newtype definitions and extension methods are outside this file in the x86 module support code.
- `_mm256_setzero_ps`, `_mm256_setzero_si256`, `_mm_set1_epi64x`, `_mm256_set1_epi64x`, and other 128/256-bit helper intrinsics are called but defined elsewhere.
- The masked and zero-masked forms of `_mm512_broadcast_f64x4` start after line 11356 and are not visible in this chunk.
- Later blend/logic wrappers after the broadcast section are outside this range and continue the same mask/select conventions.


### chunk_5be399b05045_0003 lines 11357-18271

# Chunk Research: chunk_5be399b05045_0003

Source path: `sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/x86/avx512f.rs`
Line range: 11357-18271

## Scope

This chunk covers the tail of the public AVX-512F intrinsic wrappers, the file-local LLVM intrinsic declarations, and the beginning/middle of the `#[cfg(test)]` test module. It starts inside the broadcast/blend/bitwise wrapper region and ends in the middle of the set-constructor tests, so both boundaries depend on adjacent chunks for full context.

## APIs Defined

### Broadcast, Blend, and Bitwise Vector Wrappers

The chunk defines masked double-lane broadcast wrappers:

- `_mm512_mask_broadcast_f64x4`
- `_mm512_maskz_broadcast_f64x4`

These call `_mm512_broadcast_f64x4` from an earlier chunk, convert to `f64x8`, and select either the broadcast result, the source vector, or a zero vector with `simd_select_bitmask`.

It defines mask blend wrappers for integer and float vectors:

- `_mm512_mask_blend_epi32`
- `_mm512_mask_blend_epi64`
- `_mm512_mask_blend_ps`
- `_mm512_mask_blend_pd`

Each uses `simd_select_bitmask(k, b, a)`, so set mask bits select `b` and clear bits select `a`.

It defines 512-bit bitwise operations and their masked forms:

- AND: `_mm512_and_epi32`, `_mm512_mask_and_epi32`, `_mm512_maskz_and_epi32`, `_mm512_and_epi64`, `_mm512_mask_and_epi64`, `_mm512_maskz_and_epi64`, `_mm512_and_si512`
- OR: `_mm512_or_epi32`, `_mm512_mask_or_epi32`, `_mm512_maskz_or_epi32`, `_mm512_or_epi64`, `_mm512_mask_or_epi64`, `_mm512_maskz_or_epi64`, `_mm512_or_si512`
- XOR: `_mm512_xor_epi32`, `_mm512_mask_xor_epi32`, `_mm512_maskz_xor_epi32`, `_mm512_xor_epi64`, `_mm512_mask_xor_epi64`, `_mm512_maskz_xor_epi64`, `_mm512_xor_si512`
- ANDNOT: `_mm512_andnot_epi32`, `_mm512_mask_andnot_epi32`, `_mm512_maskz_andnot_epi32`, `_mm512_andnot_epi64`, `_mm512_mask_andnot_epi64`, `_mm512_maskz_andnot_epi64`, `_mm512_andnot_si512`

The base operations use portable SIMD bitwise helpers (`simd_and`, `simd_or`, `simd_xor`) after lane reinterpretation. Masked variants compute the base operation, then select between result/source or result/zero. ANDNOT is synthesized as `(a xor all_ones) & b` using `_mm512_set1_epi32` or `_mm512_set1_epi64`.

### Mask Register Helpers

The chunk defines 16-bit AVX-512 mask operations:

- `_kand_mask16`, `_mm512_kand`
- `_kor_mask16`, `_mm512_kor`
- `_kxor_mask16`, `_mm512_kxor`
- `_knot_mask16`, `_mm512_knot`
- `_kandn_mask16`, `_mm512_kandn`
- `_kxnor_mask16`, `_mm512_kxnor`
- `_mm512_kmov`

These are implemented with ordinary Rust integer operators on `__mmask16`, then `transmute` back to the mask type. The comments note that tests expect regular scalar instructions rather than AVX-512 `k*` instructions for several helpers.

### Constructors, Loads, Stores, and Undefined Values

The chunk defines vector constructors:

- `_mm512_set_ps`, `_mm512_setr_ps`, `_mm512_set1_ps`
- `_mm512_set_pd`, `_mm512_setr_pd`, `_mm512_set1_pd`
- `_mm512_set_epi32`, `_mm512_set1_epi32`, `_mm512_set1_epi64`

`setr` constructors build lane vectors in forward order with `f32x16::new` or `f64x8::new`. Non-`r` constructors reverse their arguments by forwarding to the `setr` form. Splat constructors use `f32x16::splat`, `f64x8::splat`, `i32x16::splat`, or `i64x8::splat`.

The chunk also defines:

- `_mm512_undefined_pd`
- `_mm512_undefined_ps`
- `_mm512_loadu_pd`
- `_mm512_storeu_pd`
- `_mm512_loadu_ps`
- `_mm512_storeu_ps`

The undefined-value intrinsics return zero splats rather than actual undefined data. Unaligned loads/stores use `ptr::read_unaligned` and `ptr::write_unaligned` on raw pointers cast to `__m512d` or `__m512`.

### Floating-Point Compare Mask APIs

The chunk defines comparison wrappers for packed `__m512` and `__m512d` values, plus scalar low-lane `__m128`/`__m128d` forms.

For single-precision vectors:

- Named predicates: `_mm512_cmplt_ps_mask`, `_mm512_mask_cmplt_ps_mask`, `_mm512_cmpnlt_ps_mask`, `_mm512_mask_cmpnlt_ps_mask`, `_mm512_cmple_ps_mask`, `_mm512_mask_cmple_ps_mask`, `_mm512_cmpnle_ps_mask`, `_mm512_mask_cmpnle_ps_mask`, `_mm512_cmpeq_ps_mask`, `_mm512_mask_cmpeq_ps_mask`, `_mm512_cmpneq_ps_mask`, `_mm512_mask_cmpneq_ps_mask`, `_mm512_cmpord_ps_mask`, `_mm512_mask_cmpord_ps_mask`, `_mm512_cmpunord_ps_mask`, `_mm512_mask_cmpunord_ps_mask`
- Generic immediate forms: `_mm512_cmp_ps_mask`, `_mm512_mask_cmp_ps_mask`, `_mm512_cmp_round_ps_mask`, `_mm512_mask_cmp_round_ps_mask`

For double-precision vectors:

- Named predicates: `_mm512_cmplt_pd_mask`, `_mm512_mask_cmplt_pd_mask`, `_mm512_cmpnlt_pd_mask`, `_mm512_mask_cmpnlt_pd_mask`, `_mm512_cmple_pd_mask`, `_mm512_mask_cmple_pd_mask`, `_mm512_cmpnle_pd_mask`, `_mm512_mask_cmpnle_pd_mask`, `_mm512_cmpeq_pd_mask`, `_mm512_mask_cmpeq_pd_mask`, `_mm512_cmpneq_pd_mask`, `_mm512_mask_cmpneq_pd_mask`, `_mm512_cmpord_pd_mask`, `_mm512_mask_cmpord_pd_mask`, `_mm512_cmpunord_pd_mask`, `_mm512_mask_cmpunord_pd_mask`
- Generic immediate forms: `_mm512_cmp_pd_mask`, `_mm512_mask_cmp_pd_mask`, `_mm512_cmp_round_pd_mask`, `_mm512_mask_cmp_round_pd_mask`

For scalar low-lane comparisons:

- `_mm_cmp_ss_mask`, `_mm_mask_cmp_ss_mask`, `_mm_cmp_round_ss_mask`, `_mm_mask_cmp_round_ss_mask`
- `_mm_cmp_sd_mask`, `_mm_mask_cmp_sd_mask`, `_mm_cmp_round_sd_mask`, `_mm_mask_cmp_round_sd_mask`

Named wrappers are thin delegates to the generic forms with `_CMP_*` constants. Generic forms require constant immediate operands with `#[rustc_args_required_const]` and use `constify_imm5!` or `constify_imm5_sae!` to call LLVM intrinsics `vcmpps`, `vcmppd`, `vcmpss`, and `vcmpsd`.

### Integer Compare Mask APIs

The chunk defines unsigned and signed integer comparison masks for 32-bit and 64-bit lanes.

Unsigned 32-bit:

- `_mm512_cmplt_epu32_mask`, `_mm512_mask_cmplt_epu32_mask`
- `_mm512_cmpgt_epu32_mask`, `_mm512_mask_cmpgt_epu32_mask`
- `_mm512_cmple_epu32_mask`, `_mm512_mask_cmple_epu32_mask`
- `_mm512_cmpge_epu32_mask`, `_mm512_mask_cmpge_epu32_mask`
- `_mm512_cmpeq_epu32_mask`, `_mm512_mask_cmpeq_epu32_mask`
- `_mm512_cmpneq_epu32_mask`, `_mm512_mask_cmpneq_epu32_mask`
- `_mm512_cmp_epu32_mask`, `_mm512_mask_cmp_epu32_mask`

Signed 32-bit:

- `_mm512_cmplt_epi32_mask`, `_mm512_mask_cmplt_epi32_mask`
- `_mm512_cmpgt_epi32_mask`, `_mm512_mask_cmpgt_epi32_mask`
- `_mm512_cmple_epi32_mask`, `_mm512_mask_cmple_epi32_mask`
- `_mm512_cmpge_epi32_mask`, `_mm512_mask_cmpge_epi32_mask`
- `_mm512_cmpeq_epi32_mask`, `_mm512_mask_cmpeq_epi32_mask`
- `_mm512_cmpneq_epi32_mask`, `_mm512_mask_cmpneq_epi32_mask`
- `_mm512_cmp_epi32_mask`, `_mm512_mask_cmp_epi32_mask`

Unsigned 64-bit:

- `_mm512_cmplt_epu64_mask`, `_mm512_mask_cmplt_epu64_mask`
- `_mm512_cmpgt_epu64_mask`, `_mm512_mask_cmpgt_epu64_mask`
- `_mm512_cmple_epu64_mask`, `_mm512_mask_cmple_epu64_mask`
- `_mm512_cmpge_epu64_mask`, `_mm512_mask_cmpge_epu64_mask`
- `_mm512_cmpeq_epu64_mask`, `_mm512_mask_cmpeq_epu64_mask`
- `_mm512_cmpneq_epu64_mask`, `_mm512_mask_cmpneq_epu64_mask`
- `_mm512_cmp_epu64_mask`, `_mm512_mask_cmp_epu64_mask`

Signed 64-bit:

- `_mm512_cmplt_epi64_mask`, `_mm512_mask_cmplt_epi64_mask`
- `_mm512_cmpgt_epi64_mask`, `_mm512_mask_cmpgt_epi64_mask`
- `_mm512_cmple_epi64_mask`, `_mm512_mask_cmple_epi64_mask`
- `_mm512_cmpge_epi64_mask`, `_mm512_mask_cmpge_epi64_mask`
- `_mm512_cmpeq_epi64_mask`, `_mm512_mask_cmpeq_epi64_mask`
- `_mm512_cmpneq_epi64_mask`, `_mm512_mask_cmpneq_epi64_mask`
- `_mm512_cmp_epi64_mask`, `_mm512_mask_cmp_epi64_mask`

Direct named comparison wrappers mostly use portable SIMD comparisons (`simd_lt`, `simd_gt`, `simd_le`, `simd_ge`, `simd_eq`, `simd_ne`) followed by `simd_bitmask`. Masked named wrappers compute the unmasked mask and bitwise-AND it with `m`. Generic immediate forms call LLVM `vpcmpud`, `vpcmpd`, `vpcmpuq`, or `vpcmpq` through `constify_imm3!`.

### Constants

The chunk defines comparison, mantissa, and permutation constants:

- `_MM_CMPINT_*` values from `0x00` through `0x07`
- `_MM_MANT_NORM_*` normalization mode constants
- `_MM_MANT_SIGN_*` sign-control constants
- Full `_MM_PERM_*` table from `_MM_PERM_AAAA = 0x00` through `_MM_PERM_DDDD = 0xFF`

The permutation constants encode all four-symbol A/B/C/D lane-selection combinations and are likely consumed by permutation APIs outside this chunk.

### LLVM Intrinsic Declarations

The chunk declares an `#[allow(improper_ctypes)] extern "C"` block mapping Rust functions to LLVM x86 AVX-512 intrinsic symbols. Categories include:

- 32-bit multiply to 64-bit lanes: `vpmuldq`, `vpmuludq`
- Integer min/max: `vpmaxsd`, `vpmaxsq`, `vpminsd`, `vpminsq`, `vpmaxud`, `vpmaxuq`, `vpminud`, `vpminuq`
- Floating arithmetic and math: `vsqrtps`, `vsqrtpd`, `vaddps`, `vaddpd`, `vsubps`, `vsubpd`, `vmulps`, `vmulpd`, `vdivps`, `vdivpd`, `vmaxps`, `vmaxpd`, `vminps`, `vminpd`
- FMA variants: `vfmadd132ps`, `vfmadd132pd`, `vfmaddsub213ps`, `vfmaddsub213pd`
- Exponent/mantissa/approximate reciprocal: `vgetexpps`, `vgetexppd`, `vgetmantps`, `vgetmantpd`, `vrcp14ps`, `vrcp14pd`, `vrsqrt14ps`, `vrsqrt14pd`
- Float/integer conversions: `vcvtps2dq`, `vcvtps2udq`, `vcvtps2pd`, `vcvttps2dq`, `vcvttps2udq`, `vcvttpd2dq`, `vcvttpd2udq`
- Gather/scatter: `vgather*`, `vpgather*`, `vscatter*`, `vpscatter*`
- Compare masks: `vcmpss`, `vcmpsd`, `vcmpps`, `vcmppd`, `vpcmpuq`, `vpcmpq`, `vpcmpud`, `vpcmpd`
- Rotates, shifts, and permutations: `vprold`, `vprord`, `vprolq`, `vprorq`, variable rotate forms, logical/arithmetic shift forms, `vpermilps`, `vpermilpd`, `vpermd`, `vpermq`, `vpermps`, `vpermpd`, `vpermi2d`, `vpermi2q`, `vpermi2ps`, `vpermi2pd`

Many of these declarations support wrappers defined in earlier or later chunks, not only wrappers visible here.

## Control Flow and Implementation Patterns

Most public APIs are single-expression wrappers. Common flows are:

- Convert architectural wrapper types (`__m512`, `__m512d`, `__m512i`) into lane vectors using `as_f32x16`, `as_f64x8`, `as_i32x16`, `as_i64x8`, `as_u32x16`, or `as_u64x8`.
- Perform a portable SIMD operation or call a file-local LLVM intrinsic.
- Convert back to the public architectural type with `transmute`.
- For merge-masked operations, select between computed value and `src`.
- For zero-masked operations, select between computed value and zero.
- For mask-result operations, return a mask integer directly or after `transmute`.

Immediate-controlled APIs define a local `macro_rules! call` and dispatch via `constify_imm3!`, `constify_imm5!`, or `constify_imm5_sae!`. This enforces compile-time constant operands while keeping one public Rust function body per intrinsic.

The test module uses many independent `#[simd_test(enable = "avx512f")]` functions. Each test constructs vectors with the public constructors, calls one intrinsic or intrinsic family, and compares results with `assert_eq_m512`, `assert_eq_m512i`, `assert_eq!`, or full slice comparison for scatter tests.

## State and Data

There is no persistent runtime state. All intrinsic wrappers are pure with respect to Rust-visible state except:

- Load/store wrappers dereference caller-provided raw pointers.
- Gather/scatter tests exercise memory access through arrays and raw pointer casts.
- Scatter intrinsic declarations represent side-effecting writes.

The main state-like entities are lane masks (`__mmask8`, `__mmask16`) and immediate constants. Mask semantics are consistently lane-local: masked APIs either preserve `src`, zero inactive lanes, or AND a computed result mask with the incoming mask.

Tests allocate local arrays for gather/scatter and fill expected arrays by index. Floating-point tests rely on exact expected bit-level results for selected operations and rounding modes.

## Dependencies

Visible dependencies include:

- Public SIMD wrapper types: `__m512`, `__m512d`, `__m512i`, `__m256d`, `__m128`, `__m128d`, `__mmask8`, `__mmask16`
- Portable SIMD lane types: `f32x16`, `f64x8`, `i32x16`, `i64x8`, `u32x16`, `u64x8`, `f32x8`, `i32x8`, `u32x8`, `i32x4`, `i64x2`
- Helper methods on SIMD wrapper types: `as_f32x16`, `as_f64x8`, `as_i32x16`, `as_i64x8`, `as_u32x16`, `as_u64x8`
- Intrinsics/helpers: `simd_select_bitmask`, `simd_and`, `simd_or`, `simd_xor`, `simd_lt`, `simd_gt`, `simd_le`, `simd_ge`, `simd_eq`, `simd_ne`, `simd_bitmask`
- Conversion and memory helpers: `transmute`, `ptr::read_unaligned`, `ptr::write_unaligned`
- Immediate dispatch macros: `constify_imm3!`, `constify_imm5!`, `constify_imm5_sae!`
- Compare and rounding constants: `_CMP_*`, `_MM_FROUND_*`, `_MM_CMPINT_ENUM`, `_MM_MANTISSA_NORM_ENUM`, `_MM_MANTISSA_SIGN_ENUM`, `_MM_PERM_ENUM`
- Test infrastructure: `stdarch_test::simd_test`, `assert_eq_m512`, `assert_eq_m512i`, `crate::core_arch::x86::*`

Several called functions are defined outside this chunk, including `_mm512_broadcast_f64x4`, `_mm512_setzero_pd`, `_mm512_setzero_ps`, `_mm512_setzero_si512`, `_mm512_setr_epi32`, numerous arithmetic/FMA/min/max/conversion/gather/scatter wrappers tested in this chunk, and assertion helpers.

## Tests Covered in This Chunk

The test module begins at line 13936. The visible tests cover:

- Absolute value for `epi32` and `ps`, including mask and maskz forms.
- Integer and floating add/sub/mul/div/min/max/sqrt and their mask/maskz forms.
- FMA families for `ps`: `fmadd`, `fmsub`, `fmaddsub`, `fmsubadd`, `fnmadd`, `fnmsub`, including mask, maskz, and mask3 variants.
- Approximate reciprocal/rsqrt, exponent, and mantissa extraction for `ps`.
- Rounding-mode variants for arithmetic, FMA, min/max, getexp/getmant, and conversions.
- `cvtps`/`cvttps` to signed/unsigned 32-bit integers with mask and maskz variants.
- 32-bit-index gather/scatter for `ps` and `epi32`.
- Floating-point compare mask APIs for `ps`, scalar `ss`, and scalar `sd`.
- Unsigned and signed 32-bit integer compare masks and generic immediate compare forms.
- Start of set-constructor tests for `_mm512_set_epi32` and `_mm512_setr_epi32`; the latter continues beyond the requested line range.

## Risks and Notable Findings

- Some `assert_instr` comments explicitly note instruction-selection mismatches: blend wrappers assert moves instead of expected `vpblendm*`, `_mm512_and_epi32` emits `vpandq` instead of `vpandd`, `_mm512_andnot_epi32` and `_mm512_andnot_epi64` comments mention `vpandnq` where `vpandnd` may be expected, and mask helpers emit scalar operations instead of `k*` instructions. These may be intentional LLVM/backend limitations, but they are important for codegen expectations.
- `_mm512_mask_cmpge_epu64_mask` and `_mm512_mask_cmpge_epi64_mask` call `_mm512_cmpge_*_mask(b, a) & m`, swapping operands, while the unmasked `cmpge` forms use `simd_ge(a, b)`. This is semantically suspicious because `b >= a` is not equivalent to `a >= b`. It may be a bug unless compensated by an external convention not visible in this chunk.
- Several integer compare doc comments appear copy-pasted or inaccurate, for example signed `epi32` comparison docs that describe unsigned integers and double-precision docs that mention single-precision. Documentation drift can mislead API users even when implementations are correct.
- Some tests compare masks with bitwise NOT of narrower masks, e.g. `!_mm512_cmplt_ps_mask(...)`. Since mask aliases are integer types, this relies on truncation or exact type width. It is probably intended, but should be reviewed with mask type definitions.
- A few expected mask literals look width-odd, such as `0b01100000_0110000` and `0b000001010_00001010`. They may be harmless binary values, but visually they are easy to misread and could hide lane-count mistakes.
- `_mm512_undefined_ps` and `_mm512_undefined_pd` return zero splats. This is common for safe Rust behavior but differs from the conceptual "undefined" intrinsic and could affect tests or consumers expecting unconstrained values.
- Load/store wrappers are unsafe raw pointer operations. They correctly use unaligned access, but validity, dereferenceability, and aliasing remain caller obligations.
- Exact floating-point expected values are architecture/backend-sensitive for rounding-mode and approximate reciprocal/sqrt tests. These tests are tightly coupled to LLVM/x86 behavior.

## Unresolved Cross-Chunk References

- The chunk starts after prior definitions for broadcast and zero constructors. `_mm512_mask_broadcast_f64x4` and `_mm512_maskz_broadcast_f64x4` depend on `_mm512_broadcast_f64x4`, `_mm512_setzero_pd`, and type conversion helpers defined earlier.
- Many tests in lines 13944-18271 target wrappers implemented before this chunk, including arithmetic, FMA, min/max, sqrt, rcp/rsqrt, getexp/getmant, conversion, gather, and scatter wrappers.
- The `extern "C"` declarations are file-local dependencies for wrappers spread across earlier and later chunks. A merged report should connect each declaration to its public wrapper.
- The `_MM_PERM_*` constants are defined here, but the permutation APIs that consume them are outside this chunk.
- The test module continues after line 18271, starting with `test_mm512_setr_epi32` and additional constructor tests. Final coverage conclusions require the next chunk.


### chunk_82bb61202821_0004 lines 18272-20921

# Chunk Research: chunk_82bb61202821_0004

Source path: `sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/x86/avx512f.rs`  
Line range: 18272-20921

## Scope

This chunk is the tail of the `avx512f.rs` test module. It begins inside `test_mm512_setr_epi32` and runs through the final `}` of `mod tests`. The visible code is test-only: it does not define public AVX-512F intrinsics, type aliases, or macros. Instead, it verifies the behavior of earlier-defined x86 AVX-512F wrapper APIs through many `#[simd_test(enable = "avx512f")] unsafe fn ...` test cases.

## APIs Exercised

The chunk exercises AVX-512F constructors and memory helpers:

- Setters and zeroing: `_mm512_set_epi32`, `_mm512_setr_epi32`, `_mm512_set1_epi32`, `_mm512_setzero_si512`, `_mm512_set_ps`, `_mm512_setr_ps`, `_mm512_set1_ps`, `_mm512_setzero_ps`, `_mm512_set_pd`, `_mm512_setr_pd`.
- Unaligned memory access: `_mm512_loadu_pd`, `_mm512_storeu_pd`, `_mm512_loadu_ps`, `_mm512_storeu_ps`.
- Undefined vectors for store destinations: `_mm512_undefined_pd`, `_mm512_undefined_ps`.

It then covers 32-bit integer rotates and shifts:

- Immediate rotate/shift: `_mm512_rol_epi32`, `_mm512_ror_epi32`, `_mm512_slli_epi32`, `_mm512_srli_epi32`, `_mm512_srai_epi32`.
- Vector-count rotate/shift: `_mm512_rolv_epi32`, `_mm512_rorv_epi32`, `_mm512_sllv_epi32`, `_mm512_srlv_epi32`, `_mm512_srav_epi32`.
- 128-bit count operand shifts: `_mm512_sll_epi32`, `_mm512_srl_epi32`, `_mm512_sra_epi32`.
- For each group, the `_mask_` forms verify merge masking, and `_maskz_` forms verify zero masking.

Permutation, shuffle, extract, insert, cast, broadcast, blend, unpack, bitwise, and mask-register APIs are also tested:

- Permute and permutex: `_mm512_permute_ps`, `_mm512_permutevar_epi32`, `_mm512_permutevar_ps`, `_mm512_permutexvar_epi32`, `_mm512_permutexvar_ps`, `_mm512_permutex2var_epi32`, `_mm512_permutex2var_ps`, plus mask, maskz, and mask2 variants where present.
- Shuffle and lane movement: `_mm512_shuffle_epi32`, `_mm512_shuffle_ps`, `_mm512_shuffle_i32x4`, `_mm512_shuffle_f32x4`, `_mm512_extractf32x4_ps`, `_mm512_moveldup_ps`, `_mm512_movehdup_ps`.
- Insert/cast: `_mm512_inserti32x4`, `_mm512_insertf32x4`, `_mm512_castps128_ps512`, `_mm512_castps256_ps512`, `_mm512_castps512_ps128`, `_mm512_castps512_ps256`, `_mm512_castps_pd`, `_mm512_castps_si512`.
- Broadcast and blend: `_mm512_broadcastd_epi32`, `_mm512_broadcastss_ps`, `_mm512_broadcast_i32x4`, `_mm512_broadcast_f32x4`, `_mm512_mask_blend_epi32`, `_mm512_mask_blend_ps`.
- Unpack: `_mm512_unpackhi_epi32`, `_mm512_unpackhi_ps`, `_mm512_unpacklo_epi32`, `_mm512_unpacklo_ps`, with mask and maskz forms.
- Bitwise vector operations: `_mm512_and_epi32`, `_mm512_and_si512`, `_mm512_or_epi32`, `_mm512_or_si512`, `_mm512_xor_epi32`, `_mm512_xor_si512`, `_mm512_andnot_epi32`, and masked variants for the typed `epi32` forms.
- Opmask operations: `_mm512_kand`, `_kand_mask16`, `_mm512_kor`, `_kor_mask16`, `_mm512_kxor`, `_kxor_mask16`, `_mm512_knot`, `_knot_mask16`, `_mm512_kandn`, `_kandn_mask16`, `_mm512_kxnor`, `_kxnor_mask16`, `_mm512_kmov`.

## Control Flow

There is no production control flow in this chunk. Each test is a straight-line sequence:

1. Construct input vectors, masks, immediate selectors, or scalar mask operands.
2. Call one intrinsic wrapper under test.
3. Build the expected vector or scalar result.
4. Compare with `assert_eq_m512i`, `assert_eq_m512`, `assert_eq_m512d`, `assert_eq_m128`, `assert_eq_m256`, or scalar `assert_eq!`.

The repeated mask test pattern is important:

- A zero mask on `_mask_` APIs must preserve `src`.
- An all-lanes mask on `_mask_` APIs must equal the unmasked operation.
- A zero mask on `_maskz_` APIs must produce a zero vector.
- Partial masks, commonly `0b00000000_11111111`, verify that only the low eight 32-bit or `f32` lanes are active.

Immediate-control APIs use fixed immediates such as `1`, `2`, `0x0F`, `_MM_PERM_AADD`, and `0b00000000`. Tests for permutex2 use index vectors containing `1 << 4` to select from the second source vector.

## State

The chunk has no persistent mutable module state. All state is local to test functions:

- Local vector values are constructed with `_mm512_set*`, `_mm_set*`, and `_mm256_set*` helpers.
- Store tests allocate mutable local vector variables initialized with undefined 512-bit vectors, then write through raw pointers.
- Masks are immediate `u16` literals for 16-lane operations.
- Opmask tests use local `u16` scalar values and compare scalar boolean-register results.

The only mutation visible is in `_mm512_storeu_pd` and `_mm512_storeu_ps`, where local stack variables are overwritten through raw pointers cast to `*mut f64` or `*mut f32`.

## Dependencies

This chunk depends on surrounding test-module context outside the requested line range:

- `stdarch_test::simd_test` supplies the target-feature-gated test attribute.
- `crate::core_arch::x86::*` imports the intrinsics, vector types, helper constructors, and constants such as `_MM_PERM_AADD`.
- `crate::hint::black_box` is used in load tests to prevent unwanted optimization of source pointers.
- Assertion helpers such as `assert_eq_m512i`, `assert_eq_m512`, `assert_eq_m512d`, `assert_eq_m128`, and `assert_eq_m256` are available from the broader test support/import context, not defined in this chunk.
- All intrinsic implementations are defined earlier in `avx512f.rs` or in related architecture modules; this chunk only calls them.

The tests require AVX-512F-capable execution or the stdarch test harness's target-feature handling. Every visible test is marked `#[simd_test(enable = "avx512f")]`.

## Risks

- The chunk starts mid-test at line 18272. Any merged report must join this with the preceding chunk to capture the beginning of `test_mm512_setr_epi32`.
- These tests rely heavily on lane ordering. `_mm512_set*` uses high-to-low argument order while `_mm512_setr*` uses natural lane order; mistakes in expected vectors can silently encode the wrong semantic expectation.
- Mask expectations assume a specific mapping between low mask bits and low vector lanes. Partial-mask tests mainly exercise low-half masks, with fewer mixed high/low patterns.
- Store tests write through raw pointers into vector-typed locals. They validate unaligned store behavior but depend on the vector local's memory layout matching the intended lane interpretation.
- The cast tests intentionally reinterpret bits, not numeric values. For example, `castps_pd` expects the `f32` bit pattern reinterpreted as `f64` lanes; this is easy to misread as conversion behavior.
- Most immediate tests use one or two representative immediates rather than exhaustive selector coverage.
- Several `_si512` tests call the corresponding typed `epi32` operation in the visible code path, so the test validates alias/equivalence behavior but may not independently exercise a distinct implementation if one exists.

## Unresolved Cross-Chunk References

- The beginning of `test_mm512_setr_epi32` is immediately before this chunk and must be read with this chunk for a complete test-function boundary.
- Definitions of all tested intrinsic wrappers, their macro expansions, target-feature annotations, and LLVM intrinsic bindings are earlier in `avx512f.rs` and not visible here.
- The assertion helpers and any custom vector comparison behavior, especially for floating-point bit equality, are outside this line range.
- The opening of `mod tests`, imports, and any helper functions or macros used by these tests are outside this range.
- No final per-file synthesis is performed here; this report is one chunk input for a later merge across all chunks of `avx512f.rs`.


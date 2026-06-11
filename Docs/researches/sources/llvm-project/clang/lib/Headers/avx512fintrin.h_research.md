# Research: sources/llvm-project/clang/lib/Headers/avx512fintrin.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/lib/Headers/avx512fintrin.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Headers/avx512fintrin.h/chunk-ace4b42534bd-00001-of-00002_research.md` |
| 2 | 262144-391038 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Headers/avx512fintrin.h/chunk-ace4b42534bd-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-ace4b42534bd-00001-of-00002`

## `sources/llvm-project/clang/lib/Headers/avx512fintrin.h`

**Purpose:** This chunk is the start and large middle of Clang’s AVX-512F intrinsic header. It defines the public AVX-512F C/C++ intrinsic surface for 512-bit vectors, masks, arithmetic, conversion, permutation, compare, load/store, and scalar masked AVX-512 operations. It must be included indirectly through `<immintrin.h>`.

**Important symbols/configuration:** It defines 512-bit vector typedefs such as `__m512`, `__m512d`, `__m512i`, unaligned variants `__m512_u`/`__m512d_u`/`__m512i_u`, mask types `__mmask8` and `__mmask16`, rounding constants like `_MM_FROUND_TO_NEAREST_INT`, integer compare enum `_MM_CMPINT_ENUM`, large permutation enum `_MM_PERM_ENUM`, mantissa enums, and ternary logic enum `_MM_TERNLOG_ENUM`. Function attributes are centralized in `__DEFAULT_FN_ATTRS512`, `__DEFAULT_FN_ATTRS128`, and `__DEFAULT_FN_ATTRS`, all targeting `avx512f`; C++11 builds add `constexpr` variants.

**Implementation patterns:** Most intrinsics are `static __inline__` wrappers or macros over Clang builtins: `__builtin_ia32_*`, `__builtin_shufflevector`, `__builtin_convertvector`, `__builtin_elementwise_*`, and vector operators. Masked forms consistently use `__builtin_ia32_select{d,q,ps,pd}_512` with either a source passthrough value or zero from `_mm512_setzero_*`. Immediate-taking intrinsics are usually macros, preserving compile-time immediate behavior for compiler builtins.

**Major covered intrinsic families:** This chunk includes set/broadcast/undefined/cast/zero-extension helpers; bitwise ops; integer and floating add/sub/mul/div/min/max/sqrt/abs; reciprocal and reciprocal-sqrt estimate ops; floor/ceil/roundscale/scalef/fixup/getexp/getmant; FMA and alternating FMA/sub variants; permutes, unpack/interleave, extract, align, blend; floating and integer comparisons returning masks; integer/sign/zero-extension conversions; float/int conversion and truncation conversions; rotate and shift operations; aligned and unaligned load/store including masked forms.

**Dependencies:** The header assumes earlier x86 intrinsic headers have defined lower-width types and helpers such as `__m128`, `__m128d`, `__m128i`, `__m256`, `__m256d`, `__m256i`, `_mm_setzero_ps`, `_mm_setzero_pd`, `_mm256_setzero_ps`, `_mm256_setzero_pd`, `_mm256_setzero_si256`, comparison predicates like `_CMP_EQ_OQ`, and rounding aliases such as `_MM_FROUND_FLOOR`/`_MM_FROUND_CEIL`. It is tightly coupled to Clang’s x86 builtin namespace and target-feature dispatch.

**Integration role:** This file is source-level ABI/toolchain surface: user code includes Intel-style AVX-512 intrinsics, and Clang lowers these wrappers into LLVM IR/x86 instructions. It also documents semantic choices where an intrinsic has no direct instruction, such as zero-extension casts implemented with shuffles. No external functions are emitted because everything is inline or macro-expanded.

**Risks and sharp edges:** Aligned loads/stores like `_mm512_load_ps` and `_mm512_store_si512` dereference 64-byte-aligned vector pointers, while unaligned variants use packed may-alias structs or unaligned builtins. Several casts intentionally leave upper lanes undefined via `__builtin_nondeterministic_value` or `__builtin_ia32_undef512`. Mask width matters: `__mmask16` for 16 x 32-bit/float lanes and `__mmask8` for 8 x 64-bit/double lanes. Some signed byte conversions explicitly use `__v16qs` because plain `char` signedness is target-dependent. Many macro intrinsics evaluate arguments inside casts/builtins and rely on immediate operands being valid constants.

**Study notes:** Read masked intrinsics as “compute full operation, then select lanes from result/source/zero.” The `_mask3_` forms often use the third operand as the passthrough lane source, while normal `_mask_` forms commonly preserve the first/source operand. Conversion intrinsics split into rounded vs current-direction variants, signed vs unsigned, and truncating `cvtt` vs regular `cvt`. This chunk ends mid-definition around `_mm_maskz_scalef_sd`, so later declarations, cleanup macros, and the final include guard close are not visible here.

### Chunk 2: `chunk-ace4b42534bd-00002-of-00002`

## `sources/llvm-project/clang/lib/Headers/avx512fintrin.h`

Purpose: this chunk is a large middle-to-end portion of Clang’s AVX-512F intrinsic header. It exposes C/C++ inline functions and macros that map Intel AVX-512F intrinsic names to Clang/X86 builtins, vector casts, mask selects, scalar rounding builtins, gather/scatter builtins, and a few compiler-generic vector helpers such as `__builtin_shufflevector`, `__builtin_convertvector`, and `__builtin_reduce_*`.

Important symbols and groups:
- Scalar FP operations with rounding and masks: `_mm_scalef_ss`, `_mm_mask*_scalef_*`, `_mm_sqrt_round_*`, `_mm_mask*_sqrt_*`, `_mm_cmp*_mask`, scalar FMA variants such as `_mm_mask_fmadd_ss`, `_mm_mask3_fnmsub_sd`.
- 512-bit lane shuffles, inserts, extracts, broadcasts, permutes: `_mm512_shuffle_*`, `_mm512_insert*`, `_mm512_extract*`, `_mm512_broadcast_*`, `_mm512_permutex*`, `_mm512_permutexvar_*`.
- Narrowing conversions and masked stores: signed saturation `_mm512_cvtsepi*`, unsigned saturation `_mm512_cvtusepi*`, truncating `_mm512_cvtepi*`, plus `*_storeu_*` forms.
- Gather/scatter wrappers: `_mm512_i64gather_*`, `_mm512_i32gather_*`, `_mm512_i64scatter_*`, `_mm512_i32scatter_*`, and legacy-looking low-half aliases such as `_mm512_i32logather_pd`.
- Mask-register operations: `_mm512_kand`, `_mm512_kandn`, `_mm512_kor`, `_mm512_kxor`, `_mm512_kxnor`, `_mm512_kortest*`, `_kshiftli_mask16`, `_cvtmask16_u32`, `_cvtu32_mask16`, `_load_mask16`, `_store_mask16`.
- Streaming memory operations: `_mm512_stream_si512`, `_mm512_stream_load_si512`, `_mm512_stream_pd`, `_mm512_stream_ps`, using aligned vector typedefs and non-temporal load/store builtins.
- Compress/expand operations: `_mm512_mask_compress_*`, `_mm512_maskz_compress_*`, `*_compressstoreu_*`, `_mm512_mask_expand*`, `_mm512_maskz_expand*`, `*_expandloadu_*`.
- Constructors and aliases: `_mm512_set_epi8/16/32/64`, `_mm512_setr_*`, `_mm512_set_ps/pd`, `_mm512_mask_set1_epi32/64`, conversion-name aliases like `_mm_cvtss_i32`.
- Reductions: `_mm512_reduce_{add,mul,and,or,min,max}_epi{32,64}`, unsigned variants, FP add/mul/min/max reductions, and masked forms.

Dependencies visible in the chunk:
- Relies on AVX vector typedefs and mask types defined elsewhere in the header stack: `__m512`, `__m512d`, `__m512i`, `__m256`, `__m256i`, `__m128`, `__m128d`, `__m128i`, `__mmask8`, `__mmask16`, and internal vector types like `__v16sf`, `__v8df`, `__v16si`, `__v8di`.
- Depends heavily on Clang target builtins named `__builtin_ia32_*`; these form the ABI/toolchain contract between the public intrinsic spelling and LLVM X86 lowering.
- Uses previously defined helper intrinsics such as `_mm512_setzero_*`, `_mm512_undefined_*`, `_mm_setzero_*`, `_mm256_setzero_si256`, `_mm512_and_epi32`, `_mm512_mask_mov_epi32`, and compare intrinsics.
- Uses target attribute macros `__DEFAULT_FN_ATTRS512`, `__DEFAULT_FN_ATTRS128`, `__DEFAULT_FN_ATTRS`, and `*_CONSTEXPR`, which are undefined at the end of the header.

Integration role: this header is the public compatibility layer for AVX-512F intrinsics in Clang. User code includes `<immintrin.h>` or `<x86intrin.h>`, calls Intel-style intrinsic names, and this file type-checks/casts arguments into the exact vector builtin signatures expected by Clang. The mask variants mostly compose an operation with `__builtin_ia32_select{ps,pd,d,q}_512`, while maskz variants select zero vectors. Macros are used where immediates or rounding controls must remain compile-time visible to builtins.

Risks and sharp edges:
- Many macros evaluate arguments inside casts and nested intrinsic calls; callers should avoid side effects in macro arguments.
- Immediate operands such as shuffle controls, rounding controls, and gather/scatter scales are only cast to `int` here; validity is enforced by builtin semantics or diagnostics elsewhere.
- Pointer-based gather/scatter/store intrinsics cast `void *` or `void const *` to vector pointer types. Correct element size, scale, alignment requirements, and address validity remain the caller’s responsibility.
- Streaming load/store explicitly uses 64-byte aligned vector typedefs; misuse with unaligned memory can be ABI or runtime-sensitive.
- Reduction comments document unspecified FP behavior for operation order, NaNs, and `-0.0`; these are not deterministic scalar reductions.
- Masked reductions inject neutral values into inactive lanes. That is correct for normal identities but has edge behavior worth studying for all-zero masks, signed min/max sentinels, unsigned max/min, infinities, and NaNs.
- Some scalar helpers mutate lane 0 by indexing vector values directly, e.g. `_mm_cvtu32_sd`, `_mm_cvtu64_ss`; this relies on Clang vector extension semantics.
- This chunk ends with macro cleanup and the include guard close, so any later code cannot depend on the `__DEFAULT_FN_ATTRS*` macro names remaining defined.

Study notes:
- The repeated pattern is: cast public vector type to internal vector type, call `__builtin_ia32_*`, cast back to public type. Understanding that pattern makes most entries mechanical.
- Masked intrinsics follow two conventions: merge-masked forms preserve a passthrough operand `W`/`O`, while maskz forms use a zero vector passthrough.
- For ABI/binary-tooling work, the important mapping is not the inline function body itself but the builtin selected, since LLVM lowers those builtins to target instructions or IR intrinsics.
- The low-half gather/scatter aliases are wrappers over the main i32 gather/scatter forms after `_mm512_castsi512_si256(vindex)`, so they intentionally consume only the lower 256 bits of a 512-bit index vector.
- The final `#undef` block confirms this file is intended to avoid leaking target-attribute helper macros into later headers or user code.

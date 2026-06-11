# Research: sources/llvm-project/clang/lib/Headers/avx512vlintrin.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/lib/Headers/avx512vlintrin.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Headers/avx512vlintrin.h/chunk-dc30cab827eb-00001-of-00002_research.md` |
| 2 | 262144-327830 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Headers/avx512vlintrin.h/chunk-dc30cab827eb-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-dc30cab827eb-00001-of-00002`

## `sources/llvm-project/clang/lib/Headers/avx512vlintrin.h`

Partial Clang builtin header implementing AVX-512VL intrinsic wrappers for 128-bit and 256-bit vector widths. It is guarded against direct inclusion and expects `<immintrin.h>` to provide base SIMD types, mask types, constants, and lower-level SSE/AVX/FMA intrinsics.

Purpose: expose AVX-512VL forms of integer, floating-point, mask, memory, shuffle, conversion, scatter, compress/expand, permute, rotate, shift, and ternary-logic intrinsics. Most wrappers adapt existing 128/256-bit SSE/AVX operations to AVX-512 mask semantics using Clang `__builtin_ia32_*` builtins and vector casts.

Important configuration:
- `__DEFAULT_FN_ATTRS128` / `__DEFAULT_FN_ATTRS256`: always-inline, nodebug, `__target__("avx512vl")`, and minimum vector width attributes.
- C++11 mode adds `constexpr` via `__DEFAULT_FN_ATTRS*_CONSTEXPR`.
- Local helper vector typedefs: `__v2hi`, `__v4qi`, `__v2qi`.

Important symbol patterns:
- Compare macros: `_mm_cmp*_epi32_mask`, `_mm256_cmp*_epu64_mask`, floating `_mm_cmp_ps_mask`, `_mm256_cmp_pd_mask`, etc. Convenience predicates expand to generic compare macros with `_MM_CMPINT_*`.
- Masked arithmetic/logical wrappers: `_mm*_mask[z]_add/sub/mul/and/or/xor/...` generally compute an unmasked operation then select merge or zero passthrough.
- Floating FMA wrappers: `_mm*_mask`, `_mask3`, and `_maskz` variants for `fmadd`, `fmsub`, `fnmadd`, `fnmsub`, `fmaddsub`, `fmsubadd`.
- Compress/expand and memory operations use dedicated builtins such as `__builtin_ia32_compress*`, `expand*`, `load*mask`, `store*mask`, plus unaligned packed alias structs for plain load/storeu.
- Conversion intrinsics cover signed/unsigned int-float/double conversions and truncating variants.
- Rotate/shift intrinsics use immediate macros (`prol*`, `pror*`) and variable rotate helpers using `__builtin_elementwise_fshl/fshr`.
- Permute/shuffle/test/ternary logic wrappers use either target builtins or selection over existing AVX/SSE intrinsics.

Dependencies and integration role:
- Depends on Clang x86 builtins, vector extension types (`__v4si`, `__v8sf`, etc.), SIMD public types (`__m128`, `__m256i`, `__mmask8`), and existing intrinsics from headers included before this file.
- Acts as Clang’s public compatibility layer for AVX-512VL intrinsics: user calls map directly to compiler builtins, which then lower to LLVM IR/instructions.
- Immediate-operand intrinsics are macros rather than functions where compile-time immediates are expected by the backend.

Risks and gotchas:
- Many macros evaluate arguments through casts and builtin calls; callers should avoid side-effect-heavy expressions.
- Some operations require specific immediate ranges or scale values, but this chunk does not show validation; diagnostics depend on builtin handling.
- Aligned load/store wrappers dereference typed vector pointers directly, so alignment and aliasing expectations matter.
- Mask widths are commonly `__mmask8` even for 2-lane or 4-lane operations; inactive upper mask bits are effectively irrelevant to the visible lane count.
- This is a partial file view; trailing shuffle definitions and later cleanup/undef sections are not visible here.

Study notes:
- The dominant implementation idiom is `result = select(mask, operation(args), passthrough_or_zero)`.
- `mask` variants merge with an explicit old value, `maskz` variants merge with zero, and `mask3` FMA/permutation variants use a different operand as passthrough.
- Integer lane width determines the select builtin: `selectd` for 32-bit lanes, `selectq` for 64-bit lanes, `selectps/pd` for floating lanes.
- This header is ABI/tooling-relevant because intrinsic names, signatures, target attributes, and builtin mappings define the source-level contract users compile against.

### Chunk 2: `chunk-dc30cab827eb-00002-of-00002`

## `sources/llvm-project/clang/lib/Headers/avx512vlintrin.h`

Partial view of Clang’s AVX-512VL intrinsic header. This chunk defines many user-facing 128-bit and 256-bit AVX-512VL intrinsics as `static __inline__` functions or macros, mostly thin wrappers over Clang x86 builtins.

Purpose: expose masked, zero-masked, and unmasked forms for vector operations including shuffle, reciprocal square-root estimate, broadcast, narrowing integer conversions, extract/insert, mantissa extraction, gather, permute, align, move, and half-float conversion.

Important symbols and patterns:
- Attribute/config macros: `__DEFAULT_FN_ATTRS128`, `__DEFAULT_FN_ATTRS256`, and `_CONSTEXPR` variants decorate inline intrinsic definitions. They are undefined at the end of the header.
- Masking convention:
  - `_mask_` variants merge with old value `W`/`O`.
  - `_maskz_` variants merge with zero vectors.
  - Unmasked variants commonly pass `(__mmask8)-1`.
- Selection builtins implement merge behavior: `__builtin_ia32_selectps_*`, `selectpd_*`, `selectd_*`, `selectq_*`.
- Operation builtins include `rsqrt14*`, `pmovs*`, `pmovus*`, `pmov*`, `extract*`, `insert*`, `getmant*`, `gather3*`, `perm*`, `align*`, and `vcvtph2ps`/`vcvtps2ph`.
- Some unmasked truncating conversions use constexpr-friendly `__builtin_convertvector` and `__builtin_shufflevector` instead of instruction builtins.
- Immediate-operand intrinsics are macros, e.g. extract/insert, getmant, align, permutex, and fp16 rounding conversion.

Dependencies visible in this chunk:
- Public vector types: `__m128`, `__m128d`, `__m128i`, `__m256`, `__m256d`, `__m256i`, `__mmask8`.
- Internal vector casts: `__v4sf`, `__v8sf`, `__v2df`, `__v4df`, `__v4si`, `__v8si`, `__v2di`, `__v4di`, `__v8hi`, `__v16qi`, etc.
- Earlier intrinsic helpers are assumed available, such as `_mm_setzero_*`, `_mm256_setzero_*`, `_mm_undefined_si128`, `_mm256_shuffle_*`, `_mm*_broadcast*`, `_mm*_permutevar8x32_*`, `_mm*_move*dup_ps`.

Integration role: this is ABI-facing compiler header code. User C/C++ code including AVX-512VL intrinsics gets these names, while Clang lowers them through `__builtin_ia32_*` to target-specific IR/instructions. Correct casts and mask widths are essential because these wrappers define the source-level contract for x86 vector intrinsic APIs.

Risks and sharp edges:
- Macro intrinsics may evaluate arguments through nested macro calls; callers should avoid side-effecting expressions.
- Immediate arguments like `imm`, `C`, `B`, `I`, and `scale` are only cast here; range/constant validation is left to builtin diagnostics.
- Several narrowing conversions leave unused destination lanes undefined in unmasked forms via `_mm_undefined_si128`; consumers must not rely on padding lanes.
- Store intrinsics cast `void *` to vector element pointer types; correctness depends on builtin semantics for unaligned/masked memory behavior.
- The mixed use of instruction builtins and constexpr vector shuffles means compile-time behavior and generated instruction selection may differ by intrinsic form.

Study notes:
- Read names by pattern: source width first (`_mm` 128, `_mm256` 256), then mask mode, operation, and element type.
- For masked forms, identify the “active result” expression, then the passthrough expression selected for inactive lanes.
- The signed saturating family uses `pmovs*`; unsigned saturating uses `pmovus*`; plain truncating uses `pmov*` or `convertvector`.
- Gather wrappers encode index element width (`i32`/`i64`) and result element width/type in the builtin suffix.

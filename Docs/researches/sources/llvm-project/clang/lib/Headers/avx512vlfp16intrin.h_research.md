# Research: sources/llvm-project/clang/lib/Headers/avx512vlfp16intrin.h

Source group: `group-004929-68800dbbd813`
Grouped report: `Docs/researches/groups/group-004929-68800dbbd813_research.md`

## `sources/llvm-project/clang/lib/Headers/avx512vlfp16intrin.h`
- Purpose: Clang public intrinsic wrapper header for AVX-512 FP16 operations on 128-bit and 256-bit vectors (`__m128h`, `__m256h`) under AVX-512VL. It exposes C/C++ names that map directly to compiler builtins or vector expressions, not standalone library code.

- Configuration and gating: the header hard-requires inclusion through `<immintrin.h>` (`__IMMINTRIN_H` guard) and is further gated on `__SSE2__`. Core attributes are `__DEFAULT_FN_ATTRS128` / `__DEFAULT_FN_ATTRS256`, which force inlining, mark the required target features (`"avx512fp16,avx512vl"`), and set minimum vector width. In C++11+, many wrappers become `constexpr`.

- Important symbols:
  - Constructors/extractors: `_mm_set*_ph`, `_mm256_set*_ph`, `_mm*_cvtsh_h`, `_mm*_set1_pch`.
  - Arithmetic families with mask variants: `_mm*_add/sub/mul/div/min/max/abs/sqrt/scalef/getexp`.
  - Compare/classification macros: `_mm*_cmp_ph_mask`, `_mm*_fpclass_ph_mask`, `_mm*_getmant_ph`, `_mm*_roundscale_ph`, `_mm*_reduce_ph`.
  - Conversion-heavy API surface: FP16 <-> `pd`, `ps`, signed/unsigned 16/32/64-bit integer vectors, with rounded and truncating forms.
  - FMA and complex-half operations: `_mm*_fmadd*`, `_mm*_fnm*`, `_mm*_fcmul_pch`, `_mm*_fcmadd_pch`, `_mm*_fmul_pch`, plus alias macros like `_mm_mul_pch`.
  - Permutes and reductions: `_mm*_permutexvar_ph`, `_mm*_permutex2var_ph`, `_mm*_reduce_add/mul/min/max_ph`.

- Dependencies visible in the file:
  - Clang/GNU vector extensions and types: `__v8hf`, `__v16hf`, `__v4sf`, `__v8sf`, `__v8hi`, `__v16hi`, etc.
  - Clang builtins: `__builtin_ia32_*`, `__builtin_elementwise_*`, `__builtin_convertvector`, `__builtin_bit_cast`.
  - Other intrinsic-layer helpers declared elsewhere via `<immintrin.h>`: `_mm_setzero_ph`, `_mm256_setzero_ph`, `_mm_undefined_ph`, integer bitwise intrinsics, float zero/undefined constructors.

- Integration role: this is ABI/toolchain-facing surface area between user code and Clang codegen. Most wrappers are thin shims over target-specific builtins, while some cheaper operations use native vector arithmetic or bit tricks (`_mm_abs_ph`, conjugation via XOR with `-0.0f`). The header also standardizes the masked, zero-masked, and “mask3” calling conventions that higher-level code expects from x86 intrinsics.

- Risks and caveats:
  - Extremely compiler-specific: correctness depends on Clang understanding these builtin names and vector types.
  - Immediate-controlled macros (`getmant`, `roundscale`, `reduce`, compare predicates, fpclass) do not add extra validation here; misuse is a caller concern.
  - Semantics vary by implementation path: some conversions use exact ISA builtins, others use `__builtin_convertvector`; some math uses elementwise builtins, others dedicated x86 builtins.
  - Complex-half helpers reinterpret packed values through `float`/`ps` forms, so lane layout knowledge is required when auditing correctness.
  - Because everything is `static inline`, source compatibility is the main contract; there is no runtime fallback path in this file.

- Study notes:
  - Read the file as repeated API patterns: plain op, `_mask_*`, `_maskz_*`, sometimes `_mask3_*`.
  - Distinguish real instructions from convenience wrappers: direct vector ops (`+`, `-`, `*`, `/`) and aliases are simpler than builtin-backed operations.
  - The most important architectural detail is the header’s role as a naming/typing adapter for Clang codegen, not as an algorithmic implementation.

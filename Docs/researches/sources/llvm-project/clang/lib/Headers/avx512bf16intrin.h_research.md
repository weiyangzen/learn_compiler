# Research: sources/llvm-project/clang/lib/Headers/avx512bf16intrin.h

Source group: `group-004925-746a872ae73e`
Grouped report: `Docs/researches/groups/group-004925-746a872ae73e_research.md`

## `sources/llvm-project/clang/lib/Headers/avx512bf16intrin.h`
Purpose: this header exposes AVX-512 BF16 intrinsics for bfloat16 conversion and dot-product operations. It is only reachable through `<immintrin.h>` and is additionally gated by `__SSE2__`.

Important symbols/configuration: it defines BF16 vector aliases `__v32bf` and `__m512bh`, plus deprecated alias `__bfloat16`. `__DEFAULT_FN_ATTRS512` and `__DEFAULT_FN_ATTRS` mark wrappers with `__target__("avx512bf16")`; constexpr variants are enabled in C++11+. The visible API centers on `_mm_cvtsbh_ss`, `_mm512_cvtne2ps_pbh`, `_mm512_cvtneps_pbh`, `_mm512_dpbf16_ps`, and `_mm512_cvtpbh_ps`, with mask and maskz variants for each conversion/compute family.

Dependencies: implementations use AVX-512 BF16-specific builtins such as `__builtin_ia32_cvtne2ps2bf16_512`, `__builtin_ia32_cvtneps2bf16_512_mask`, and `__builtin_ia32_dpbf16ps_512`, plus selection builtins like `__builtin_ia32_selectpbf_512` and `__builtin_ia32_selectps_512`. The header also assumes externally defined vector/types/helpers such as `__m256bh`, `__m512`, mask types, `_mm512_setzero_si512`, `_mm256_setzero_si256`, and `_mm512_setzero_ps`.

Integration role: this is the Clang front-end bridge for AVX-512 BF16 source APIs. It normalizes BF16 conversions and masked accumulation semantics into compiler builtins so user code can target BF16 instructions without writing inline assembly.

Risks: BF16 support is feature- and type-sensitive. `__bf16`/`__m256bh` must already exist via surrounding headers/toolchain support. Masked wrappers differ between merge and zero semantics, so using the wrong variant changes numerical behavior. The dot-product APIs accumulate into FP32 lanes, which is important for precision expectations. The `__SSE2__` outer guard means availability is not solely tied to `avx512bf16`.

Study notes: this file is much more structured than `avx2intrin.h`: one scalar conversion, packed narrowing conversions, BF16 dot product, then BF16-to-FP32 expansion. It is a good example of how Clang models newer ISA extensions mostly as thin wrappers over dedicated target builtins, with mask behavior factored through select builtins rather than custom control flow.

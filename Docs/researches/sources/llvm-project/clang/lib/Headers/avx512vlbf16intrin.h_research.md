# Research: sources/llvm-project/clang/lib/Headers/avx512vlbf16intrin.h

Source group: `group-004927-167153496da5`
Grouped report: `Docs/researches/groups/group-004927-167153496da5_research.md`

## `sources/llvm-project/clang/lib/Headers/avx512vlbf16intrin.h`
- Purpose: AVX-512 BF16 VL header for bfloat16 conversion and BF16 dot-product intrinsics on 128-bit and 256-bit vectors.
- Important symbols/config: gated by `__SSE2__`; attributes target `avx512vl,avx512bf16`; visible APIs include `cvtne2ps` pairwise narrowing, `cvtneps` narrowing, `dpbf16_ps`, scalar `float -> __bf16` helper `_mm_cvtness_sbh`, and BF16-to-float expansion via `_mm_cvtpbh_ps` / `_mm256_cvtpbh_ps` with mask forms.
- Dependencies: relies on BF16 vector types `__m128bh`, `__m256bh`, scalar `__bf16`, selection builtins like `selectpbf_*` / `selectps_*`, BF16 conversion builtins, `dpbf16ps_*`, and `__builtin_convertvector`.
- Integration role: bridges BF16 storage/compute formats to FP32 accumulation paths, matching common ML kernels where inputs are BF16 and accumulation stays in float.
- Risks: narrowing conversions are “round to nearest even” instruction semantics, not arbitrary truncation; several return shapes are non-obvious, e.g. 256-bit float input narrowing to 128-bit BF16 output; mask widths sometimes cover output elements, not source float count.
- Study notes: the file naturally splits into three blocks: float->BF16 packing, BF16 dot-product accumulation, and BF16->float expansion. Track result widths carefully.

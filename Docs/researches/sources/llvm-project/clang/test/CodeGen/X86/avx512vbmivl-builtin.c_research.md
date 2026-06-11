# Research: sources/llvm-project/clang/test/CodeGen/X86/avx512vbmivl-builtin.c

Source group: `group-005728-feb3b24f3f9e`
Grouped report: `Docs/researches/groups/group-005728-feb3b24f3f9e_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx512vbmivl-builtin.c`
- Purpose: AVX-512 VBMI + VL + BW coverage for 128-bit and 256-bit byte permutation and multishift intrinsics.
- Configuration: requires `+avx512vbmi`, `+avx512vl`, and `+avx512bw`; runs in C/C++, 32/64-bit Darwin, with and without the experimental constant interpreter.
- Important symbols: `_mm/_mm256_permutexvar_epi8`, `_permutex2var_epi8`, `_mask2_`, `_mask_`, `_maskz_`, plus `_mm/_mm256_multishift_epi64_epi8`. Expected lowering uses `permvar.qi.128/256`, `vpermi2var.qi.128/256`, and `pmultishift.qb.128/256`.
- Dependencies: `<immintrin.h>` and helper matchers `match_v16qu` / `match_v32qu`.
- Integration role: complements the 512-bit VBMI test by proving the same intrinsics lower correctly in VL mode and that `+avx512bw` is present for byte-lane operations.
- Risks: naming is slightly inconsistent (`builtin` singular in filename), which matters when grepping. Only representative constexpr permutations are checked; there is no full combinatorial mask/index coverage.
- Study notes: the test patterns are scaled-down versions of the 512-bit VBMI cases, useful for comparing how the same semantics map onto 16-byte and 32-byte vectors.

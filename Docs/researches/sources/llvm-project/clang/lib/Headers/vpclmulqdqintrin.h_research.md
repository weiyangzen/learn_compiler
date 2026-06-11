# Research: sources/llvm-project/clang/lib/Headers/vpclmulqdqintrin.h

Source group: `group-004942-63a052cfac33`
Grouped report: `Docs/researches/groups/group-004942-63a052cfac33_research.md`

## `sources/llvm-project/clang/lib/Headers/vpclmulqdqintrin.h`
- Purpose: exposes VPCLMULQDQ carry-less multiply intrinsics for AVX2-width and, conditionally, AVX-512-width vectors.
- Important symbols/configuration: `_mm256_clmulepi64_epi128` maps to `__builtin_ia32_pclmulqdq256`; `_mm512_clmulepi64_epi128` is only available when `__AVX512FINTRIN_H` is already active and maps to `__builtin_ia32_pclmulqdq512`.
- Dependencies: must be reached through `<immintrin.h>`; relies on vector types `__m256i`, `__m512i`, `__v4di`, `__v8di`, and the corresponding x86 builtins.
- Integration role: thin x86 crypto/bit-manipulation frontend for polynomial multiply instructions used by GHASH and similar code.
- Risks/study notes: the immediate `I` is cast to `char` with no constant-enforcement helper here; inclusion discipline matters because the header intentionally errors on direct use.

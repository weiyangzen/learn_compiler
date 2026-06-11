# Research: sources/llvm-project/clang/test/CodeGen/X86/sha512-builtins.c

Source group: `group-005735-6c98b9652032`
Grouped report: `Docs/researches/groups/group-005735-6c98b9652032_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/sha512-builtins.c`
- Purpose: verifies SHA-512 vector intrinsics lower correctly on both x86_64 and i386.
- Key symbols/config: `_mm256_sha512msg1_epi64`, `_mm256_sha512msg2_epi64`, `_mm256_sha512rnds2_epi64`; run lines require `+sha512`.
- Dependencies/integration: uses `<immintrin.h>`; checks `llvm.x86.vsha512msg1/msg2/rnds2` with `<4 x i64>` and `<2 x i64>` operand shapes.
- Risks/study notes: focused on AVX-width 256-bit forms only; useful for studying operand-type asymmetry where one source operand is `__m128i`.

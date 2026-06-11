# Research: sources/llvm-project/clang/test/CodeGen/X86/sm4-builtins.c

Source group: `group-005735-6c98b9652032`
Grouped report: `Docs/researches/groups/group-005735-6c98b9652032_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/sm4-builtins.c`
- Purpose: verifies SM4 key schedule and round intrinsics for 128-bit and 256-bit vectors.
- Key symbols/config: `_mm_sm4key4_epi32`, `_mm256_sm4key4_epi32`, `_mm_sm4rnds4_epi32`, `_mm256_sm4rnds4_epi32`; run lines require `+sm4`.
- Dependencies/integration: uses `<immintrin.h>`; checks lowering to `llvm.x86.vsm4key4*` and `llvm.x86.vsm4rnds4*`.
- Risks/study notes: coverage is width-specific and codegen-only; no constexpr or invalid-operand coverage here.

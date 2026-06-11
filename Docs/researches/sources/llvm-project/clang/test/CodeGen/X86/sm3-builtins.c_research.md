# Research: sources/llvm-project/clang/test/CodeGen/X86/sm3-builtins.c

Source group: `group-005735-6c98b9652032`
Grouped report: `Docs/researches/groups/group-005735-6c98b9652032_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/sm3-builtins.c`
- Purpose: codegen tests for SM3 cryptographic intrinsics.
- Key symbols/config: `_mm_sm3msg1_epi32`, `_mm_sm3msg2_epi32`, `_mm_sm3rnds2_epi32(..., 127)`; run lines require `+sm3`.
- Dependencies/integration: uses `<immintrin.h>`; checks lowering to `llvm.x86.vsm3msg1/msg2/rnds2`.
- Risks/study notes: immediate operand handling matters for `_mm_sm3rnds2_epi32`; this file proves one valid constant path, while invalid-range handling is split to the next file.

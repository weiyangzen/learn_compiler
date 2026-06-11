# Research: sources/llvm-project/clang/test/CodeGen/X86/sm4-evex-builtins.c

Source group: `group-005735-6c98b9652032`
Grouped report: `Docs/researches/groups/group-005735-6c98b9652032_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/sm4-evex-builtins.c`
- Purpose: extends SM4 coverage to EVEX/512-bit forms gated by AVX10.2.
- Key symbols/config: `_mm512_sm4key4_epi32`, `_mm512_sm4rnds4_epi32`; run lines require both `+sm4` and `+avx10.2`.
- Dependencies/integration: uses `<immintrin.h>` and `<stddef.h>`; checks 512-bit lowering to `llvm.x86.vsm4key4512` / `vsm4rnds4512`.
- Risks/study notes: good indicator that feature composition matters; failure could come from either SM4 builtin exposure or EVEX-width enablement.

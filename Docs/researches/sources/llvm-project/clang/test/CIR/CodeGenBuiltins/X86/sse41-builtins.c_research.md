# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/sse41-builtins.c

Source group: `group-005067-69c6cf79f07d`
Grouped report: `Docs/researches/groups/group-005067-69c6cf79f07d_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/sse41-builtins.c`
- Purpose: SSE4.1 vector builtin coverage for signed 32-bit lane multiplication and blend operations over integer, float, and double vectors.
- Key symbols/config: requires `+sse4.1`; tests `_mm_mul_epi32`, `_mm_blend_epi16`, `_mm_blend_pd`, and `_mm_blend_ps`. Lowerings are shift/ashr/mul expansion for `_mm_mul_epi32` and constant `shufflevector` masks for the blend intrinsics.
- Integration/risk/study notes: like the SSE2 multiply test, `_mm_mul_epi32` is decomposed into generic IR rather than a dedicated intrinsic, so sign-extension via shift pairs is central. The blend tests are simple but useful references for immediate-to-shuffle-mask translation.

# Research: sources/llvm-project/clang/test/CodeGen/X86/ssse3-builtins.c

Source group: `group-005735-6c98b9652032`
Grouped report: `Docs/researches/groups/group-005735-6c98b9652032_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/ssse3-builtins.c`
- Purpose: SSSE3 intrinsic coverage for abs, alignr, horizontal add/sub, saturated horizontal ops, multiply-add, rounded multiply, byte shuffle, and sign control.
- Key symbols/config: `_mm_abs_epi8/16/32`, `_mm_alignr_epi8`, `_mm_hadd*`, `_mm_hsub*`, `_mm_hadds_epi16`, `_mm_hsubs_epi16`, `_mm_maddubs_epi16`, `_mm_mulhrs_epi16`, `_mm_shuffle_epi8`, `_mm_sign_epi8/16/32`, with many `TEST_CONSTEXPR` checks.
- Dependencies/integration: uses `<immintrin.h>` and helpers; validates both direct `llvm.x86.ssse3.*` intrinsics and generic shuffle-based special cases for `alignr`.
- Risks/study notes: `_mm_alignr_epi8` is a notable study point because large immediates collapse to different shuffle/zero forms; constexpr coverage exercises nontrivial lane semantics.

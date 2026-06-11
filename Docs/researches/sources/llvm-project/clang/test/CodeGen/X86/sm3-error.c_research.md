# Research: sources/llvm-project/clang/test/CodeGen/X86/sm3-error.c

Source group: `group-005735-6c98b9652032`
Grouped report: `Docs/researches/groups/group-005735-6c98b9652032_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/sm3-error.c`
- Purpose: negative semantic test for SM3 immediate-range checking.
- Key symbols/config: `_mm_sm3rnds2_epi32(..., 256)` with `expected-error` for valid range `[0, 255]`; run line uses `-verify`.
- Dependencies/integration: depends on `<immintrin.h>` and Clang’s diagnostics verifier.
- Risks/study notes: important because many x86 builtins require compile-time immediates; this ensures the header builtin enforces range before IR generation.

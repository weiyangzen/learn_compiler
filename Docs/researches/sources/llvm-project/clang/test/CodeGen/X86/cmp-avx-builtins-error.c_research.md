# Research: sources/llvm-project/clang/test/CodeGen/X86/cmp-avx-builtins-error.c

Source group: `group-005732-0f2d815daa38`
Grouped report: `Docs/researches/groups/group-005732-0f2d815daa38_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/cmp-avx-builtins-error.c`
Purpose: Sema negative test for AVX comparison intrinsics requiring 5-bit immediate predicates.  
Key symbols/config: `_mm_cmp_{pd,sd,ps,ss}` calls with immediate `32`; `expected-error` checks range `[0, 31]`.  
Dependencies/integration: `<immintrin.h>`; run with `-fsyntax-only -verify`.  
Risks/study notes: catches compile-time immediate validation, not IR lowering.

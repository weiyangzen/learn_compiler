# Research: sources/llvm-project/clang/test/CodeGen/X86/builtin-clzero.c

Source group: `group-005732-0f2d815daa38`
Grouped report: `Docs/researches/groups/group-005732-0f2d815daa38_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/builtin-clzero.c`
Purpose: smoke test for `_mm_clzero`.  
Key symbols/config: single wrapper `test_mm_clzero`; `RUN:` enables `+clzero`.  
Dependencies/integration: `<x86intrin.h>`; checks `llvm.x86.clzero`.  
Risks/study notes: validates header exposure through `x86intrin.h` rather than `immintrin.h`.

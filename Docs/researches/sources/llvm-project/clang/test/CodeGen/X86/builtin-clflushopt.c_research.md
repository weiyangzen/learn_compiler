# Research: sources/llvm-project/clang/test/CodeGen/X86/builtin-clflushopt.c

Source group: `group-005732-0f2d815daa38`
Grouped report: `Docs/researches/groups/group-005732-0f2d815daa38_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/builtin-clflushopt.c`
Purpose: smoke test for `_mm_clflushopt`.  
Key symbols/config: single wrapper `test_mm_clflushopt`; `RUN:` requires `+clflushopt`.  
Dependencies/integration: `<immintrin.h>`; expected IR is `llvm.x86.clflushopt`.  
Risks/study notes: minimal coverage, only presence and lowering.

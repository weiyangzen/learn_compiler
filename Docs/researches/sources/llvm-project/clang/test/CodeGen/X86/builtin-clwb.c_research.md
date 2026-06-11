# Research: sources/llvm-project/clang/test/CodeGen/X86/builtin-clwb.c

Source group: `group-005732-0f2d815daa38`
Grouped report: `Docs/researches/groups/group-005732-0f2d815daa38_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/builtin-clwb.c`
Purpose: smoke test for `_mm_clwb`.  
Key symbols/config: one wrapper and a single `RUN:` with `+clwb`.  
Dependencies/integration: `<immintrin.h>`; checks `llvm.x86.clwb`.  
Risks/study notes: another one-intrinsic plumbing test.

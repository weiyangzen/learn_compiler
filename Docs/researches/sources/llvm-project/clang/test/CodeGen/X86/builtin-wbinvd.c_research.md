# Research: sources/llvm-project/clang/test/CodeGen/X86/builtin-wbinvd.c

Source group: `group-005732-0f2d815daa38`
Grouped report: `Docs/researches/groups/group-005732-0f2d815daa38_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/builtin-wbinvd.c`
Purpose: smoke test for cache write-back/invalidate builtin `_wbinvd`.  
Key symbols/config: single wrapper with x86_64 and i386 `RUN:` lines.  
Dependencies/integration: `<x86intrin.h>`; lowers to `llvm.x86.wbinvd()`.  
Risks/study notes: zero-operand privileged-style intrinsic, so the test is purely about builtin exposure and IR emission.

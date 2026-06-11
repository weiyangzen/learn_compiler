# Research: sources/llvm-project/clang/test/CodeGen/X86/builtin-wbnoinvd.c

Source group: `group-005732-0f2d815daa38`
Grouped report: `Docs/researches/groups/group-005732-0f2d815daa38_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/builtin-wbnoinvd.c`
Purpose: smoke test for `_wbnoinvd`.  
Key symbols/config: one wrapper gated by `+wbnoinvd`.  
Dependencies/integration: `<immintrin.h>`; checks `llvm.x86.wbnoinvd()`.  
Risks/study notes: minimal feature-enable test.

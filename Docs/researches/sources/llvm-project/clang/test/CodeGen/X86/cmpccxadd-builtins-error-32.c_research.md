# Research: sources/llvm-project/clang/test/CodeGen/X86/cmpccxadd-builtins-error-32.c

Source group: `group-005732-0f2d815daa38`
Grouped report: `Docs/researches/groups/group-005732-0f2d815daa38_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/cmpccxadd-builtins-error-32.c`
Purpose: negative test showing `_cmpccxadd_epi32` is unavailable on i386.  
Key symbols/config: single call under `+cmpccxadd` expecting “undeclared function”.  
Dependencies/integration: `<immintrin.h>`; pure header/Sema availability check.  
Risks/study notes: documents that this feature is 64-bit-only at the frontend surface.

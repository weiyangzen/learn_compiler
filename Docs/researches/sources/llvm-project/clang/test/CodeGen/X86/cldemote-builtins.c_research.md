# Research: sources/llvm-project/clang/test/CodeGen/X86/cldemote-builtins.c

Source group: `group-005732-0f2d815daa38`
Grouped report: `Docs/researches/groups/group-005732-0f2d815daa38_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/cldemote-builtins.c`
Purpose: verifies CLDEMOTE builtin exposure through both spellings.  
Key symbols/config: `test_cldemote` calls `_cldemote` and `_mm_cldemote` in one function; `RUN:` covers i386/x86_64 with `+cldemote`.  
Dependencies/integration: `<immintrin.h>`; both names must lower to `llvm.x86.cldemote`.  
Risks/study notes: aliasing between legacy and `_mm_` spellings is the main concern.

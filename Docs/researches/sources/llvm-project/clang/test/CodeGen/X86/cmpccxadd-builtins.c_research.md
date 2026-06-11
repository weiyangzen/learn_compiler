# Research: sources/llvm-project/clang/test/CodeGen/X86/cmpccxadd-builtins.c

Source group: `group-005732-0f2d815daa38`
Grouped report: `Docs/researches/groups/group-005732-0f2d815daa38_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/cmpccxadd-builtins.c`
Purpose: exhaustive positive CodeGen test for all 16 CMPCCXADD condition-code enumerators.  
Key symbols/config: `test_*` wrappers map each `_CMPCCX_*` macro to `_cmpccxadd_epi32/64`; `CHECK` lines assert the final immediate value passed to `llvm.x86.cmpccxadd{32,64}`.  
Dependencies/integration: `<immintrin.h>` and `<stddef.h>`; primarily tests enum-to-immediate frontend lowering.  
Risks/study notes: the file is repetitive by design and serves as the truth table for condition-code macro numbering.

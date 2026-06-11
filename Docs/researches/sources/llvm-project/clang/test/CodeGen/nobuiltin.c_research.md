# Research: sources/llvm-project/clang/test/CodeGen/nobuiltin.c

Source group: `group-005772-78372921834f`
Grouped report: `Docs/researches/groups/group-005772-78372921834f_research.md`

## `sources/llvm-project/clang/test/CodeGen/nobuiltin.c`
Purpose: backend-oriented test that `-fno-builtin` and `-fno-builtin-memset` affect assembly-level optimization of checked `strcpy` and memset idioms.  
Important symbols/configuration: `PR13497` checks whether `__builtin___strcpy_chk` is optimized away; `PR4941` checks loop-to-`memset` formation.  
Dependencies/integration: ties Clang frontend builtin policy to later optimization/codegen decisions visible in assembly.  
Risks/study notes: unlike attribute tests above, this one validates end-to-end optimization behavior rather than just IR attributes.

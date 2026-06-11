# Research: sources/llvm-project/clang/test/OpenMP/amdgcn_target_init_temp_alloca.cpp

Source group: `group-005842-0913062d15e2`
Grouped report: `Docs/researches/groups/group-005842-0913062d15e2_research.md`

## `sources/llvm-project/clang/test/OpenMP/amdgcn_target_init_temp_alloca.cpp`
Purpose: regression check around temporary allocas in the prologue of an AMDGCN target kernel. Important symbol is `test_amdgcn_target_temp_alloca()`; FileCheck inspects the outlined kernel entry to ensure `DYN_PTR_ADDR`, `VAR_ADDR`, `VAR2_ADDR`, and their addrspace casts are laid out as expected before storing captured variables. Dependencies are target kernel outlining and stack slot formation in addrspace(5). Risk/study note: this is narrowly aimed at a previous misordering/assertion issue.

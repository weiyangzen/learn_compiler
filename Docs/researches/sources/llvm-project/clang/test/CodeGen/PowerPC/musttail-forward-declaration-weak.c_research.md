# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/musttail-forward-declaration-weak.c

Source group: `group-005174-7b5d3f01ecf3`
Grouped report: `Docs/researches/groups/group-005174-7b5d3f01ecf3_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/musttail-forward-declaration-weak.c`
This is the same forward-declaration shape, but with a later `weak` definition. The important symbol is `[[clang::musttail]] return func2(i);`, which must diagnose because weak linkage keeps the call effectively external for PPC tail-call rules. It guards linkage-sensitive `musttail` validation.

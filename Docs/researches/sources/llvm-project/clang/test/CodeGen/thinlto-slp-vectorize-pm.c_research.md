# Research: sources/llvm-project/clang/test/CodeGen/thinlto-slp-vectorize-pm.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/thinlto-slp-vectorize-pm.c`
Purpose: verifies SLP vectorization option propagation through ThinLTO backend execution. `foo` is a reduction-like loop checked for `extractelement`; the risk is backend failure to respect `-vectorize-slp` or `-mllvm -vectorize-slp=false`.

# Research: sources/llvm-project/clang/test/OpenMP/amdgcn_weak_alias.c

Source group: `group-005842-0913062d15e2`
Grouped report: `Docs/researches/groups/group-005842-0913062d15e2_research.md`

## `sources/llvm-project/clang/test/OpenMP/amdgcn_weak_alias.c`
Purpose: checks how C weak/strong aliases interact with `declare target` variables and functions across host and AMDGCN device IR. Important symbols are `__One/__Two/__Three`, their aliased exported names, and aliased globals `*_var`; host checks include offloading entries only for declare-target globals, while device checks ensure hidden aliases and addrspace casts for globals. Dependencies are alias emission, offload-entry registration, and device global address-space lowering. Risk/study note: alias visibility and which declarations become offload entries are the key integration points.

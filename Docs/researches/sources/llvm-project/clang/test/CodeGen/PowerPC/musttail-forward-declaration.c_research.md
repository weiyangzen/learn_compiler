# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/musttail-forward-declaration.c

Source group: `group-005174-7b5d3f01ecf3`
Grouped report: `Docs/researches/groups/group-005174-7b5d3f01ecf3_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/musttail-forward-declaration.c`
This is the positive control: a plain forward declaration followed by a normal definition in the same TU. `external_call2` is expected to compile with `musttail` and no diagnostics on PPC64/PPC64LE Linux. Its integration role is showing that later TU-local resolution is sufficient when the callee is not inline/weak/external in the problematic sense.

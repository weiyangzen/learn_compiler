# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-dmf-paired-vec-memops-builtin-err.c

Source group: `group-005174-7b5d3f01ecf3`
Grouped report: `Docs/researches/groups/group-005174-7b5d3f01ecf3_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-dmf-paired-vec-memops-builtin-err.c`
This is a narrower negative gate for DMF paired-vector-memops builtins under `target("no-paired-vector-memops")`. The tested symbols are the `dmxvi8gerx4*` and `pmdmxvi8gerx4*` builtins, all of which must emit `mma,paired-vector-memops` diagnostics. Its role is ensuring paired-vector-memops remains a separately enforced feature, not implicitly absorbed elsewhere.

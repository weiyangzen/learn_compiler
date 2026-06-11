# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/musttail-weak.c

Source group: `group-005174-7b5d3f01ecf3`
Grouped report: `Docs/researches/groups/group-005174-7b5d3f01ecf3_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/musttail-weak.c`
This test splits behavior by platform: on Linux, `musttail` to a `weak` function is rejected as an external call; on AIX, `musttail` is rejected outright as unsupported. `func2` is weakly defined in the TU, so the file specifically guards both linkage-sensitive and target-wide diagnostics via `verify=aix`/`verify=linux`.

# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/musttail-indirect.cpp

Source group: `group-005174-7b5d3f01ecf3`
Grouped report: `Docs/researches/groups/group-005174-7b5d3f01ecf3_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/musttail-indirect.cpp`
This is a negative `musttail` test for indirect calls. `name` casts integer `1` to a function pointer and then uses `[[clang::musttail]] return fn(params);`, which must fail because PPC cannot tail-call indirect calls in this mode. The risk guarded here is over-permissive `musttail` acceptance in the frontend.

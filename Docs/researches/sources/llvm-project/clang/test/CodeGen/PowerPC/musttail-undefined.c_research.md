# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/musttail-undefined.c

Source group: `group-005174-7b5d3f01ecf3`
Grouped report: `Docs/researches/groups/group-005174-7b5d3f01ecf3_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/musttail-undefined.c`
This is the undefined-callee case: `foo` is declared but never defined. `bar` must diagnose on `[[clang::musttail]] return foo(x);` because the call remains external. It reinforces that PPC `musttail` acceptance depends on knowing the call can be emitted as a valid tail call.

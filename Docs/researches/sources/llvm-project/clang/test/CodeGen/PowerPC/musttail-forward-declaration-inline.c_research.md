# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/musttail-forward-declaration-inline.c

Source group: `group-005174-7b5d3f01ecf3`
Grouped report: `Docs/researches/groups/group-005174-7b5d3f01ecf3_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/musttail-forward-declaration-inline.c`
This is a negative `musttail` diagnostic test where the callee is only forward-declared as `inline` at the call site. `external_call2` must fail because PPC cannot guarantee external-call tail calls here, even though `func2` is later defined. The study point is that `inline` does not make the early call locally tail-callable on PPC.

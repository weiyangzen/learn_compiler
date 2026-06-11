# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/musttail-inline.c

Source group: `group-005174-7b5d3f01ecf3`
Grouped report: `Docs/researches/groups/group-005174-7b5d3f01ecf3_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/musttail-inline.c`
This file checks that calling an `inline` function from `bar` with `musttail` is still rejected on PPC. The key symbols are `foo` and `bar`, with the expected external-call-tail-call diagnostic. It is another linkage/form-of-definition edge case for `musttail` analysis.

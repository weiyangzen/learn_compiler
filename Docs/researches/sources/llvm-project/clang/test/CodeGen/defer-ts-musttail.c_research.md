# Research: sources/llvm-project/clang/test/CodeGen/defer-ts-musttail.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/defer-ts-musttail.c`
Purpose: negative test for experimental C23 `_Defer` with `[[clang::musttail]]`. Symbols `foo` and `bar` verify Clang rejects tail calls that would skip pending cleanups; study note is cleanup scheduling currently blocks musttail correctness.
